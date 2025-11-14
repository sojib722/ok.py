import re
import asyncio
import aiohttp
import logging
import json
import os
import shlex
import time
import uuid
from urllib.parse import urlparse, parse_qs, unquote
from bs4 import BeautifulSoup
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup, InlineQueryResultArticle, InputTextMessageContent
from telegram.ext import ApplicationBuilder, CommandHandler, MessageHandler, CallbackQueryHandler, filters, ContextTypes, InlineQueryHandler
from telegram import error as tg_error 
from functools import wraps 
from math import ceil

# --- Logging Setup ---
logging.basicConfig(
    format='%(asctime)s - %(levelname)s - %(message)s',
    level=logging.INFO
)
logger = logging.getLogger(__name__)

# ---------------- Config ----------------
BOT_TOKEN = "8568492361:AAGtspa5ilfYvgZyFCBcmpWn67Jx_1UYpTc" 
ADMIN_IDS = [5504394333] 
USER_AGENT = "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36"
REQUEST_TIMEOUT = 20
MAX_WALK = 8
DEAD_LINK_CHECKER_TIMEOUT = 10
DEAD_LINK_STATUS_CODES = [404, 403, 500]
INACTIVE_USER_CLEANUP_DAYS = 7
FLOOD_LIMIT_COUNT = 2 
FLOOD_LIMIT_WINDOW_SECONDS = 180 
DAILY_LIMIT = 20
DAILY_LIMIT_PERIOD_HOURS = 12
FILTERS_FILE = "filters.json"
USER_DATA_FILE = "user_data.json" 
VIDEO_DATA_FILE = "video_data.json" 
BOT_SETTINGS_FILE = "bot_settings.json" 
MANDATORY_JOIN_CHAT_ID = "@CineFinderBD" 

# NEW: Episode Pagination Config
EPISODES_PER_PAGE = 40 

# NEW: Link Deletion Timeout
LINK_DELETE_TIMEOUT_SECONDS = 180 

SCANNER_REGISTRY = {
    "gdflix": "scan_gdflix",
    "hubcloud": "scan_hubcloud",
    "cinecloud": "scan_cinecloud",
    "driveseed": "scan_gdflix",
}

filters_dict = {}
scanning_users = set() 
user_rate_limits = {}
user_ids = set() 
VIDEO_FILE_ID_OR_LINK = None 
VIDEO_CAPTION = None 
GROUP_MODE_ENABLED = True 

# --- Bot Settings Management (New) ---
def load_bot_settings():
    global GROUP_MODE_ENABLED
    try:
        if os.path.exists(BOT_SETTINGS_FILE):
            with open(BOT_SETTINGS_FILE, 'r') as f:
                data = json.load(f)
                GROUP_MODE_ENABLED = data.get("group_mode_enabled", True)
            logger.info(f"✅ Loaded bot settings. Group Mode: {GROUP_MODE_ENABLED}")
    except Exception as e:
        logger.error(f"❌ Error loading bot settings: {e}")
        GROUP_MODE_ENABLED = True 

def save_bot_settings():
    try:
        data = {
            "group_mode_enabled": GROUP_MODE_ENABLED
        }
        with open(BOT_SETTINGS_FILE, 'w') as f:
            json.dump(data, f, indent=2)
        logger.info(f"✅ Saved bot settings. Group Mode: {GROUP_MODE_ENABLED}")
    except Exception as e:
        logger.error(f"❌ Error saving bot settings: {e}")


# --- Video Data Management (No Change) ---
def load_video_data():
    global VIDEO_FILE_ID_OR_LINK, VIDEO_CAPTION
    try:
        if os.path.exists(VIDEO_DATA_FILE):
            with open(VIDEO_DATA_FILE, 'r', encoding='utf-8') as f:
                data = json.load(f)
                VIDEO_FILE_ID_OR_LINK = data.get("file_id_or_link")
                VIDEO_CAPTION = data.get("caption")
            logger.info(f"✅ Loaded video data from {VIDEO_DATA_FILE}. File/Link: {VIDEO_FILE_ID_OR_LINK}")
    except Exception as e:
        logger.error(f"❌ Error loading video data: {e}")

def save_video_data():
    try:
        data = {
            "file_id_or_link": VIDEO_FILE_ID_OR_LINK,
            "caption": VIDEO_CAPTION
        }
        with open(VIDEO_DATA_FILE, 'w', encoding='utf-8') as f:
            json.dump(data, f, ensure_ascii=False, indent=2)
        logger.info(f"✅ Saved video data to {VIDEO_DATA_FILE}")
    except Exception as e:
        logger.error(f"❌ Error saving video data: {e}")


# --- User Data Management (No Change) ---
def load_user_data():
    global user_ids
    try:
        if os.path.exists(USER_DATA_FILE):
            with open(USER_DATA_FILE, 'r') as f:
                data = json.load(f)
                user_ids = set(data.get("user_ids", []))
            logger.info(f"✅ Loaded {len(user_ids)} user IDs from {USER_DATA_FILE}")
    except Exception as e:
        logger.error(f"❌ Error loading user data: {e}")
        user_ids = set()

def save_user_data():
    try:
        with open(USER_DATA_FILE, 'w') as f:
            json.dump({"user_ids": list(user_ids)}, f)
        logger.info(f"✅ Saved {len(user_ids)} user IDs to {USER_DATA_FILE}")
    except Exception as e:
        logger.error(f"❌ Error saving user data: {e}")

def add_user_id(user_id):
    if user_id not in user_ids:
        user_ids.add(user_id)
        save_user_data()

# --- Filter Management Functions (No Change) ---
def load_filters():
    global filters_dict
    try:
        if os.path.exists(FILTERS_FILE):
            with open(FILTERS_FILE, 'r', encoding='utf-8') as f:
                filters_dict = json.load(f)
            logger.info(f"✅ Loaded {len(filters_dict)} filters from {FILTERS_FILE}")
        else:
            filters_dict = {}
            logger.info("✅ No existing filters file found, starting fresh")
    except Exception as e:
        logger.error(f"❌ Error loading filters: {e}")
        filters_dict = {}

def save_filters():
    try:
        with open(FILTERS_FILE, 'w', encoding='utf-8') as f:
            json.dump(filters_dict, f, ensure_ascii=False, indent=2)
        logger.info(f"✅ Saved {len(filters_dict)} filters to {FILTERS_FILE}")
    except Exception as e:
        logger.error(f"❌ Error saving filters: {e}")

def add_filter(keyword, data_type, display_title, image_url, description, content):
    """Adds a filter with explicit type, keyword, display title, image URL, description, and JSON content."""
    keyword_lower = keyword.lower().strip()
    
    if data_type not in ['series', 'movie']:
        return False

    try:
        processed_content = json.loads(content)
        if not isinstance(processed_content, dict):
             return False 
             
    except json.JSONDecodeError:
        logger.error(f"Invalid JSON format for filter ({data_type}): {content}")
        return False 

    filters_dict[keyword_lower] = {
        "type": data_type,
        "keyword": keyword.strip(),
        "title": display_title.strip(), 
        "image_url": image_url.strip(), 
        "description": description.strip(), 
        "content": processed_content,
    }
    save_filters()
    return True

def remove_filter(keyword):
    keyword_lower = keyword.lower().strip()
    if keyword_lower in filters_dict:
        del filters_dict[keyword_lower]
        save_filters()
        return True
    return False

def find_filter_by_keyword(keyword):
    keyword_lower = keyword.lower().strip()
    return filters_dict.get(keyword_lower)

def normalize_text(text):
    """Removes punctuation and extra spaces for fuzzy matching."""
    if not text:
        return ""
    # Remove all characters that are NOT alphanumeric or space
    text = re.sub(r'[^\w\s]', '', text) 
    # Replace multiple spaces with a single space
    text = re.sub(r'\s+', ' ', text).strip()
    return text.lower()


def get_matching_filter(text):
    text_lower = text.lower().strip()
    normalized_input = normalize_text(text_lower)
    
    # 1. Exact match (Highest priority)
    if text_lower in filters_dict:
        return filters_dict[text_lower]
    
    # 2. Fuzzy Match (New Check)
    fuzzy_match = None
    if normalized_input:
        for keyword, filter_data in filters_dict.items():
            normalized_keyword = normalize_text(keyword)
            if normalized_input == normalized_keyword:
                 # Found an exact match after normalization (e.g., input "Chainsaw Man" matches stored "Chainsaw Man – The Movie")
                 fuzzy_match = filter_data
                 break
            # Also check if normalized input is a substring of the normalized keyword
            if normalized_input in normalized_keyword:
                 # If we find a unique best fuzzy match, return it
                 if not fuzzy_match:
                      fuzzy_match = filter_data
                 else:
                     # If we find more than one fuzzy match, we fall back to the multiple match list
                     fuzzy_match = None
                     break
            
    if fuzzy_match:
         return fuzzy_match
         
    # 3. Substring match for multiple filters (For Selection Menu)
    potential_matches = []
    
    # Check if the entire input text is a substring of any filter's keyword
    for keyword, filter_data in filters_dict.items():
        if text_lower in keyword:
             potential_matches.append(filter_data)
             
    # Check if any filter's keyword is a substring of the input text
    if not potential_matches:
        for keyword, filter_data in filters_dict.items():
            if keyword in text_lower:
                return filter_data # Return a single match
                
    if len(potential_matches) > 1:
        # Return a list of all potential matches for the new handling logic
        # Sort by length of keyword for better relevance (shorter keywords are usually more generic)
        return sorted(potential_matches, key=lambda x: len(x['keyword']))
    elif len(potential_matches) == 1:
        # If only one match, treat it as the result
        return potential_matches[0]

    return None


# --- Utility Functions (No Change) ---
def update_and_check_rate_limit(user_id):
    current_time = time.time()
    
    if user_id not in user_rate_limits:
        user_rate_limits[user_id] = {
            'last_scans': [],
            'daily_count': 0,
            'daily_reset_time': current_time + (DAILY_LIMIT_PERIOD_HOURS * 3600),
            'last_activity': current_time 
        }

    user_data = user_rate_limits[user_id]
    user_data['last_activity'] = current_time 

    if current_time > user_data['daily_reset_time']:
        user_data['daily_count'] = 0
        user_data['daily_reset_time'] = current_time + (DAILY_LIMIT_PERIOD_HOURS * 3600)
    
    if user_data['daily_count'] >= DAILY_LIMIT:
        time_left = int(user_data['daily_reset_time'] - current_time)
        hours = time_left // 3600
        minutes = (time_left % 3600) // 60
        return (False, f"❌ <b>Daily Limit Exceeded!</b>\n\nYou have used your <b>{DAILY_LIMIT} scans</b> for this {DAILY_LIMIT_PERIOD_HOURS} hour period.\nTry again in {hours} hours and {minutes} minutes.")

    time_window_ago = current_time - FLOOD_LIMIT_WINDOW_SECONDS
    user_data['last_scans'] = [t for t in user_rate_limits[user_id]['last_scans'] if t > time_window_ago]
    
    if len(user_data['last_scans']) >= FLOOD_LIMIT_COUNT:
        time_to_wait = int(user_data['last_scans'][0] - time_window_ago)
        
        wait_minutes = time_to_wait // 60
        wait_seconds = time_to_wait % 60
        
        wait_msg = ""
        if wait_minutes > 0:
            wait_msg += f"{wait_minutes} minute{'s' if wait_minutes > 1 else ''}"
        if wait_seconds > 0:
            if wait_minutes > 0:
                wait_msg += " and "
            wait_msg += f"{wait_seconds} second{'s' if wait_seconds > 1 else ''}"
        
        return (False, f"⏳ <b>Too Fast!</b>\n\nYou can only send <b>{FLOOD_LIMIT_COUNT} messages/links per {FLOOD_LIMIT_WINDOW_SECONDS//60} minutes</b>.\nPlease wait {wait_msg}.")
        
    user_data['last_scans'].append(current_time)
    user_data['daily_count'] += 1
    user_data['last_scans'] = user_data['last_scans'][-FLOOD_LIMIT_COUNT:] 

    return (True, None)

async def cleanup_user_rate_limits():
    while True:
        await asyncio.sleep(24 * 3600)  
        
        current_time = time.time()
        cutoff_time = current_time - (INACTIVE_USER_CLEANUP_DAYS * 24 * 3600)
        
        users_to_cleanup = []
        for user_id, user_data in user_rate_limits.items():
            if user_data.get('last_activity', 0) < cutoff_time:
                users_to_cleanup.append(user_id)
        
        for user_id in users_to_cleanup:
            del user_rate_limits[user_id]
        
        logger.info(f"🧹 Cleaned up rate limit data for {len(users_to_cleanup)} inactive users.")

def clean_url(u: str) -> str:
    if not u: return u
    u = u.strip().strip('\'"').strip(';')
    u = re.sub(r'[)\].,;:\s\n\r]+$', '', u)
    u = re.sub(r'(?:<[^>]+>|\s|' + re.escape('☠') + r')+$', '', u) 
    u = u.replace('\\/', '/')
    return unquote(u).strip()

def is_direct_media(url: str) -> bool:
    if not url: return False
    url_low = url.lower()
    return 'googleusercontent.com' in url_low or any(ext in url_low for ext in ('.mp4', '.m3u8', '.webm', '.mkv', '.ts')) or 'busycdn.' in url_low or 'flapdoodle.cyou' in url_low or 'cdncloud.website' in url_low or 'cloudflarestorage.com' in url_low or '.r2.dev' in url_low

def unwrap_fastcdn(url: str):
    parsed = urlparse(url)
    if 'fastcdn-dl.pages.dev' in parsed.netloc:
        q = parse_qs(parsed.query)
        for k in ('url', 'u', 'link'):
            if k in q and q[k]:
                return clean_url(unquote(q[k][0])) 
    return None

def extract_candidates(html):
    candidates = set()
    for m in re.findall(r'https?://[^\s"\'<>]+', html):
        candidates.add(clean_url(m))
    for m in re.findall(r'https?://gpdl2.hubcdn.fans/[^\s"\'<>]+', html):
        candidates.add(clean_url(m))
    return list(candidates)

def is_valid_url(url_string):
    try:
        result = urlparse(url_string)
        is_img_file = url_string.lower().endswith(('.jpg', '.jpeg', '.png', '.webp', '.gif'))
        return all([result.scheme in ['http', 'https', 't.me'], result.netloc]) or is_img_file
    except Exception:
        return False

def escape_html(text):
    text = str(text)
    text = text.replace('&', '&amp;')
    text = text.replace('<', '&lt;')
    text = text.replace('>', '&gt;')
    return text

async def get_file_details_from_url(session, url, host_hint=None):
    filename = "Unknown"
    filesize_mb = "Unknown"
    
    if not 'googleusercontent.com' in url.lower() and not 'cdncloud.website' in url.lower() and not 'cloudflarestorage.com' in url.lower() and not '.r2.dev' in url.lower():
        parsed = urlparse(url)
        path = parsed.path
        if path:
             filename = unquote(path.split('/')[-1])
             filename = re.sub(r'[\?#].*$', '', filename)
             filename = filename if len(filename) > 5 else "Media_File.mp4"
             
    headers = {"User-Agent": USER_AGENT, "Accept": "*/*"}
    
    try:
        async with session.head(url, headers=headers, timeout=5, allow_redirects=True) as r:
            
            # 1. Content-Disposition থেকে filename
            cd = r.headers.get('Content-Disposition')
            if cd:
                fn_match = re.search(r'filename\*=UTF-8\'\'([^\s;]+)|filename="([^\s;"]+)"', cd)
                if fn_match:
                    filename = unquote(fn_match.group(1) or fn_match.group(2))
                    filename = filename.strip('"\'')
            
            # 2. Content-Length থেকে filesize
            cl = r.headers.get('Content-Length')
            if cl and cl.isdigit():
                size_bytes = int(cl)
                filesize_mb = f"{size_bytes / (1024 * 1024):.2f} MB"
                
    except Exception as e:
        logger.warning(f"[!] File details HEAD error for {url}: {e}")
        
    # 3. Path থেকে filename (যদি উপরে না পাওয়া যায়)
    if filename == "Unknown" or (len(filename.strip()) < 5 and not any(ext in filename.lower() for ext in ['.mp4', '.mkv'])):
        
        parsed = urlparse(url)
        path = parsed.path
        
        if path:
            # URL Parameters থেকে filename
            query = parse_qs(parsed.query)
            if 'filename' in query and query['filename']:
                 temp_name = query['filename'][0]
                 filename = unquote(temp_name)
                 filename = re.sub(r'[\?#].*$', '', filename).strip()
            
            # Path parts থেকে filename
            if filename == "Unknown" or len(filename) < 5:
                path_parts = [p for p in path.split('/') if p]
                if len(path_parts) > 0:
                    temp_name = path_parts[-1]
                    
                    if len(temp_name) > 30 and '.' not in temp_name:
                        pass
                    else:
                        filename = unquote(temp_name)
                        filename = re.sub(r'[\?#].*$', '', filename).strip()

        # 4. Fallback to default name
        if filename == "Unknown" or len(filename) < 5:
            if host_hint:
                prefix = ""
                if "cinecloud" in host_hint.lower():
                    prefix = "CineCloud_Video"
                elif "hubcloud" in host_hint.lower():
                    prefix = "HubCloud_Video"
                elif "gdflix" in host_hint.lower() or "driveseed" in host_hint.lower():
                     prefix = "GdFlix_Video"
                else:
                    prefix = "Direct_Download"
                    
                filename = f"{prefix}_{str(int(time.time()))}.mp4"
            else:
                 filename = "Direct_Download_File.mp4"

        logger.info(f"[*] Derived filename for {urlparse(url).netloc}: {filename}")
        
    return filename, filesize_mb


# ============== SCANNER FUNCTIONS (No Change) ==============
async def fetch(session, url, current_step=None, total_steps=None, msg_to_edit=None):
    headers = {"User-Agent": USER_AGENT, "Accept": "*/*"}
    
    try:
        if msg_to_edit and current_step and total_steps:
            netloc = urlparse(url).netloc
            update_text = f"⏳ <b>Scanning link (Step {current_step}/{total_steps})...</b>\n\n<i>Fetching:</i> <code>{netloc}</code>"
            if isinstance(msg_to_edit, Update):
                await msg_to_edit.message.edit_text(update_text, parse_mode='HTML')
            else:
                 await msg_to_edit.edit_text(update_text, parse_mode='HTML')

    except Exception as e:
        logger.warning(f"Failed to update scan status: {e}")
        
    try:
        async with session.get(url, headers=headers, timeout=REQUEST_TIMEOUT, allow_redirects=True) as r:
            text = await r.text(errors='ignore')
            return text, str(r.url)
    except Exception as e:
        logger.warning(f"[!] Fetch error for {url}: {e}")
        return "", url

async def head_follow(session, url, current_step=None, total_steps=None, msg_to_edit=None):
    headers = {"User-Agent": USER_AGENT, "Accept": "*/*"}
    
    try:
        if msg_to_edit and current_step and total_steps:
            netloc = urlparse(url).netloc
            update_text = f"⏳ <b>Scanning link (Step {current_step}/{total_steps})...</b>\n\n<i>Following redirect on:</i> <code>{netloc}</code>"
            if isinstance(msg_to_edit, Update):
                await msg_to_edit.message.edit_text(update_text, parse_mode='HTML')
            else:
                await msg_to_edit.edit_text(update_text, parse_mode='HTML')
    except Exception as e:
        logger.warning(f"Failed to update scan status: {e}")
        
    try:
        async with session.head(url, headers=headers, timeout=REQUEST_TIMEOUT, allow_redirects=True) as r:
            return str(r.url)
    except Exception as e:
        logger.warning(f"[!] HEAD error for {url}: {e}")
        return url

async def scan_gdflix(url: str, msg_to_edit):
    seen = set()
    q = [clean_url(url)]
    step = 0

    async with aiohttp.ClientSession() as session:
        while q and step < MAX_WALK:
            u = q.pop(0)
            if not u or u in seen: continue
            seen.add(u)
            step += 1
            
            # 1. Direct Media Check and FastCDN Unwrap
            uw = unwrap_fastcdn(u)
            if uw: u = uw

            if is_direct_media(u): 
                filename, filesize = await get_file_details_from_url(session, u, host_hint="gdflix")
                return f"{u}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"

            # 2. HEAD Follow Check
            final_h = await head_follow(session, u, step, MAX_WALK, msg_to_edit)
            if final_h != u:
                if is_direct_media(final_h): 
                    filename, filesize = await get_file_details_from_url(session, final_h, host_hint="gdflix")
                    return f"{final_h}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
                q.insert(0, final_h)
                continue

            # 3. GET Fetch for Content
            html, final_g = await fetch(session, u, step, MAX_WALK, msg_to_edit)
            
            # --- Enhanced Scan Logic (Prioritized Checks) ---
            
            # A. New Check: cdn.video-leech.pro links 
            video_leech_match = re.search(r'https?://(?:cdn\.video-leech\.pro|driveseed\.org)/[^\s"\'<>]+', html + "\n" + final_g)
            if video_leech_match:
                v_link = clean_url(video_leech_match.group(0))
                
                logger.info(f"[Gdflix] Found video-leech/driveseed link: {v_link}. Following...")
                
                # Follow the video-leech link's redirect (which should lead to GUC)
                final_guc_url = await head_follow(session, v_link, step, MAX_WALK, msg_to_edit)
                
                guc_match = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', final_guc_url)

                if guc_match: 
                    direct_url = clean_url(guc_match.group(0))
                    filename, filesize = await get_file_details_from_url(session, direct_url, host_hint="gdflix")
                    return f"{direct_url}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
                elif 'video-leech.pro' in final_guc_url.lower() or 'driveseed.org' in final_guc_url.lower():
                     # If it redirects to another video-leech link, continue the loop with it
                     logger.info(f"[Gdflix] video-leech/driveseed redirect to: {final_guc_url}. Pushing to queue.")
                     q.insert(0, final_guc_url)
                     continue
            
            # B. Check for fastcdn-dl.pages.dev links
            fastcdn_match = re.search(r'https?://fastcdn-dl\.pages\.dev/\?[^\s"\'<>]+', html)
            if fastcdn_match:
                f = clean_url(fastcdn_match.group(0))
                uw2 = unwrap_fastcdn(f)
                if uw2: 
                    if is_direct_media(uw2):
                        filename, filesize = await get_file_details_from_url(session, uw2, host_hint="gdflix")
                        return f"{uw2}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
                    else:
                        logger.info(f"[Gdflix] Found fastcdn link, unwrapped to: {uw2}. Pushing to queue.")
                        q.insert(0, uw2)
                        continue
                        
            # C. Check for busycdn links
            busycdn_match = re.search(r'https?://[^\s"\'<>]*busycdn\.[^\s"\'<>]+', html)
            if busycdn_match:
                b = clean_url(busycdn_match.group(0))
                final_b = await head_follow(session, b, step, MAX_WALK, msg_to_edit)
                inner = unwrap_fastcdn(final_b)
                if inner: 
                    if is_direct_media(inner):
                        filename, filesize = await get_file_details_from_url(session, inner, host_hint="gdflix")
                        return f"{inner}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
                    else:
                        logger.info(f"[Gdflix] Found busycdn link, followed to: {final_b}, unwrapped to: {inner}. Pushing inner to queue.")
                        q.insert(0, inner)
                        continue
                elif is_direct_media(final_b):
                    filename, filesize = await get_file_details_from_url(session, final_b, host_hint="gdflix")
                    return f"{final_b}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
                elif 'busycdn' in final_b.lower():
                     logger.info(f"[Gdflix] Found busycdn link, followed to: {final_b}. Pushing final_b to queue.")
                     q.insert(0, final_b)
                     continue
                
            # D. Check for Googleusercontent (GUC) links
            m = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', html + "\n" + final_g)
            if m: 
                direct_url = clean_url(m.group(0))
                filename, filesize = await get_file_details_from_url(session, direct_url, host_hint="gdflix")
                return f"{direct_url}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
                
            # E. Check for generic media links
            m4 = re.search(r'https?://[^\s"\'<>]+(?:\.mp4|\.m3u8|\.webm|\.mkv|\.ts)[^\s"\'<>]*', html)
            if m4: 
                direct_url = clean_url(m4.group(0))
                filename, filesize = await get_file_details_from_url(session, direct_url, host_hint="gdflix")
                return f"{direct_url}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"

        return None

async def scan_hubcloud(initial_url: str, msg_to_edit):
    async with aiohttp.ClientSession() as session:
        
        parsed_url = urlparse(initial_url)
        path_parts = parsed_url.path.split('/')
        
        is_drive_link = len(path_parts) >= 3 and path_parts[1].lower() == 'drive'
        is_video_link = len(path_parts) >= 3 and path_parts[1].lower() == 'video'
        
        direct_link = None 
        
        if is_video_link or is_drive_link:
            
            # Step 1: Find the GamerXyt link
            await msg_to_edit.edit_text(f"⏳ <b>Scanning link (Step 1/3)...</b>\n\n<i>Fetching HubCloud Link for GamerXyt URL...</i>", parse_mode='HTML')
            html1, current_url1 = await fetch(session, initial_url, 1, 3, None)
            
            gx_link = next((clean_url(c) for c in extract_candidates(html1) if "gamerxyt.com/hubcloud.php" in c or "gamerxyt.com/hubcdn.php" in c), None)
            
            if not gx_link: return None

            # Step 2: Fetch the GamerXyt link to find the HubCDN Pixel link
            await msg_to_edit.edit_text(f"⏳ <b>Scanning link (Step 2/3)...</b>\n\n<i>Fetching GamerXyt Link for HubCDN Pixel URL...</i>", parse_mode='HTML')
            html2, current_url2 = await fetch(session, gx_link, 2, 3, None)
            
            pixel_link_match = re.search(r'https?://(?:pixel\.hubcdn\.fans|gpdl2\.hubcdn\.fans)/[^\s"\'<>]+', html2)
            
            if not pixel_link_match: 
                logger.warning(f"[HubCloud] Step 2 failed to find pixel link in {gx_link}")
                return None
            
            pixel_link = clean_url(pixel_link_match.group(0))
            
            # Step 3: Follow the HubCDN Pixel link redirect to find the final Googleusercontent link
            await msg_to_edit.edit_text(f"⏳ <b>Scanning link (Step 3/3)...</b>\n\n<i>Following HubCDN Pixel Link for Final Direct URL...</i>", parse_mode='HTML')
            
            final_guc_url = await head_follow(session, pixel_link, 3, 3, None) 
            
            guc_match = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', final_guc_url)
            
            direct_link = clean_url(guc_match.group(0)) if guc_match else None
        
        # 4. Final Result Processing
        if direct_link:
            filename, filesize = await get_file_details_from_url(session, direct_link, host_hint="hubcloud")
            return f"{direct_link}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
            
        return None

async def scan_cinecloud(initial_url: str, msg_to_edit):
    async with aiohttp.ClientSession() as session:
        step = 1
        f_match = re.search(r'/f/([a-f0-9]+)', initial_url)
        direct_link = None
        
        if f_match:
            
            wait_url = initial_url.replace('/f/', '/w/')
            await msg_to_edit.edit_text(f"⏳ <b>Scanning link (Step {step}/3)...</b>\n\n<i>Redirecting to wait page...</i>", parse_mode='HTML')
            html2, current_url2 = await fetch(session, wait_url, step, 3, None)
            step += 1
            
            if 'login' in current_url2.lower() or 'get login url' in html2.lower() or 'google account' in html2.lower():
                 m2 = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', html2)
                 if m2: direct_link = clean_url(m2.group(0))
            else:
                if is_direct_media(current_url2): direct_link = current_url2
                if not direct_link:
                    await msg_to_edit.edit_text(f"⏳ <b>Scanning link (Step {step}/3)...</b>\n\n<i>Fetching final video link...</i>", parse_mode='HTML')
                    final_html, _ = await fetch(session, current_url2, step, 3, None)
                    m_final = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', final_html)
                    if m_final: direct_link = clean_url(m_final.group(0))
                
        elif '/w/' in initial_url:
             
             await msg_to_edit.edit_text(f"⏳ <b>Scanning link (Step {step}/2)...</b>\n\n<i>Fetching wait page...</i>", parse_mode='HTML')
             html, current_url = await fetch(session, initial_url, step, 2, None)
             step += 1
             
             if 'login' in current_url.lower() or 'get login url' in html.lower() or 'google account' in html.lower():
                 m = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', html)
                 if m: direct_link = clean_url(m.group(0))
             else:
                 if is_direct_media(current_url): direct_link = current_url
                 if not direct_link:
                     m_no_login = re.search(r'https://video-downloads\.googleusercontent\.com/[^\s"\'<>]+', html)
                     if m_no_login: direct_link = clean_url(m_no_login.group(0))

        if direct_link:
            filename, filesize = await get_file_details_from_url(session, direct_link, host_hint="cinecloud")
            return f"{direct_link}\n\n📦 <b>File Name:</b> <code>{escape_html(filename)}</code>\n💾 <b>Size:</b> {filesize}"
        
        return None


async def universal_scan(url: str, msg_to_edit):
    url_lower = url.lower()
    
    # Check specific keywords first
    for keyword, scanner_name in SCANNER_REGISTRY.items():
        if keyword in url_lower or keyword.replace('cloud', '') in url_lower.replace('cloud', ''):
            await msg_to_edit.edit_text(f"⏳ <b>Scanning link...</b>\n\n<i>Selected Scanner:</i> <b>{keyword.capitalize()}</b>", parse_mode='HTML')
            result = await globals()[scanner_name](url, msg_to_edit)
            if result: return result, f"{keyword.capitalize()}"
    
    # Then try all scanners as fallback
    for keyword, scanner_name in SCANNER_REGISTRY.items():
        if not (keyword in url_lower or keyword.replace('cloud', '') in url_lower.replace('cloud', '')):
             await msg_to_edit.edit_text(f"⏳ <b>Scanning link...</b>\n\n<i>Attempting Auto-Scan with:</i> <b>{keyword.capitalize()}</b>", parse_mode='HTML')
             result = await globals()[scanner_name](url, msg_to_edit)
             if result: return result, f"Auto ({keyword.capitalize()})"
    
    return None, "Auto (None)"


# --- Decorator for Mandatory Join Check (New) ---
def force_join_check(func):
    @wraps(func)
    async def wrapper(update: Update, context: ContextTypes.DEFAULT_TYPE, *args, **kwargs):
        if update.effective_chat.type != update.effective_chat.PRIVATE:
            # Only apply this logic in private chat
            return await func(update, context, *args, **kwargs)
        
        user_id = update.effective_user.id
        
        if user_id in ADMIN_IDS:
             # Admins are exempt from the check
             return await func(update, context, *args, **kwargs)
             
        try:
            # Check if user is a member, restricted, left, or admin
            member = await context.bot.get_chat_member(MANDATORY_JOIN_CHAT_ID, user_id)
            status = member.status
            
            # Allow: member, administrator, creator
            if status in ['member', 'administrator', 'creator']:
                return await func(update, context, *args, **kwargs)
            else:
                 # If status is 'left', 'kicked', 'banned', or 'restricted' (and not member)
                 pass
                 
        except tg_error.BadRequest as e:
            # This happens if the user ID is invalid, or the bot is not in the mandatory channel.
            if "chat not found" in str(e).lower() or "user not in the chat" in str(e).lower():
                 logger.warning(f"Bot is not admin or channel ID ({MANDATORY_JOIN_CHAT_ID}) is invalid for mandatory join check. Bypassing check.")
                 # Bypass check if bot can't perform it, but log a warning.
                 return await func(update, context, *args, **kwargs)
            else:
                 logger.error(f"Error checking user membership in private chat: {e}")
                 # In case of an unexpected error, still allow the function to proceed
                 return await func(update, context, *args, **kwargs)
        except Exception as e:
             logger.error(f"General error during mandatory join check: {e}")
             # In case of any other unexpected error, allow the function to proceed
             return await func(update, context, *args, **kwargs)

        # The user is not a member (or status is not 'member', 'administrator', 'creator')
        join_link_markup = InlineKeyboardMarkup([[
            InlineKeyboardButton("🔗 Group/Channel Join করুন", url=f"https://t.me/{MANDATORY_JOIN_CHAT_ID.strip('@')}")
        ]])
        
        await update.message.reply_text(
            "⚠️ <b>Access Denied!</b>\n\n"
            f"এই বটের সুবিধাগুলি ব্যবহার করার জন্য আপনাকে প্রথমে আমাদের <b>Group/Channel</b> এ জয়েন করতে হবে।\n"
            f"দয়া করে নিচের বাটনে ক্লিক করে জয়েন করুন।", 
            reply_markup=join_link_markup, 
            parse_mode='HTML'
        )

    return wrapper

# NEW: Job function to delete the message
async def delete_link_message_job(context: ContextTypes.DEFAULT_TYPE):
    job_data = context.job.data
    chat_id = job_data['chat_id']
    message_id = job_data['message_id']
    
    try:
        await context.bot.delete_message(chat_id=chat_id, message_id=message_id)
        logger.info(f"✅ Deleted message {message_id} in chat {chat_id} after {LINK_DELETE_TIMEOUT_SECONDS}s.")
    except tg_error.BadRequest as e:
        if "message to delete not found" in str(e).lower() or "message can't be deleted" in str(e).lower():
             logger.info(f"Message {message_id} already deleted or non-deletable in chat {chat_id}.")
        else:
             logger.error(f"❌ Error deleting message {message_id} in chat {chat_id}: {e}")
    except Exception as e:
         logger.error(f"❌ General error deleting message {message_id} in chat {chat_id}: {e}")


# ============== BOT COMMAND HANDLERS (New/Updated Functions) ==============

async def toggle_group_mode(update: Update, context: ContextTypes.DEFAULT_TYPE, enable: bool):
    global GROUP_MODE_ENABLED
    
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return
        
    old_state = GROUP_MODE_ENABLED
    GROUP_MODE_ENABLED = enable
    save_bot_settings()

    status_text = "Enabled" if enable else "Disabled"
    
    if old_state == enable:
        await update.message.reply_text(
            f"⚠️ <b>Group/Bot Mode is already {status_text}!</b>\n\n"
            f"Group/Bot Mode: <b>{status_text}</b>"
            , parse_mode='HTML'
        )
    else:
        await update.message.reply_text(
            f"✅ <b>Group/Bot Mode {status_text} Successfully!</b>\n\n"
            f"এই মোডটি <b>{status_text}</b> থাকলেও, লিঙ্ক স্ক্যানিং এবং ফিল্টার প্রসেসিং <b>সর্বদা চালু</b> থাকবে। এই টগলটি শুধুমাত্র অতিরিক্ত গ্রুপ-সংক্রান্ত আচরণের (যদি থাকে) জন্য ব্যবহৃত হয়।",
            parse_mode='HTML'
        )

async def offbot_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Disables the bot for link/filter processing in groups/private chat (but not admin commands)."""
    await toggle_group_mode(update, context, False)

async def onbot_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    """Enables the bot for link/filter processing in groups/private chat."""
    await toggle_group_mode(update, context, True)


@force_join_check
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    add_user_id(user_id) 
    
    start_payload = context.args[0] if context.args else None
    
    # --- Group Mode Check (Keep this check for /start in groups) ---
    if not GROUP_MODE_ENABLED and update.effective_chat.type in [update.effective_chat.GROUP, update.effective_chat.SUPERGROUP]:
        # If in a group and disabled, only proceed with filter/scan logic if a deep-linked /start
        if not start_payload and not (update.message.text and f'@{context.bot.username}' in update.message.text):
            return # Silently exit if not an explicit action
    # --- End Group Mode Check ---


    # 1. ভিডিও মেসেজ পাঠানো (যদি সেট করা থাকে)
    if VIDEO_FILE_ID_OR_LINK and VIDEO_CAPTION:
        try:
            if is_valid_url(VIDEO_FILE_ID_OR_LINK):
                await update.message.reply_video(
                    video=VIDEO_FILE_ID_OR_LINK,
                    caption=VIDEO_CAPTION,
                    parse_mode='HTML',
                )
            else: 
                await update.message.reply_video(
                    video=VIDEO_FILE_ID_OR_LINK,
                    caption=VIDEO_CAPTION,
                    parse_mode='HTML'
                )
        except Exception as e:
            logger.error(f"Failed to send start video to user {user_id}: {e}")
            await update.message.reply_text(
                f"🎬 <b>Welcome to FilmGrabberAi!</b>\n\n{VIDEO_CAPTION}",
                parse_mode='HTML'
            )

    # 2. Start payload (Inline Search) হ্যান্ডলিং
    if start_payload:
        matching_filter = find_filter_by_keyword(start_payload.lower())
        if matching_filter:
            await _send_filter_menu_for_start(update, matching_filter)
            return

        
    # 3. ডিফল্ট স্টার্ট মেসেজ (যদি ভিডিও সেট করা না থাকে বা ভিডিও পাঠানোর পর)
    if not (VIDEO_FILE_ID_OR_LINK and VIDEO_CAPTION):
        await update.message.reply_text(
            "🎬 <b>Welcome to FilmGrabberAi!</b>\n\n"
            "✨ <b>আপনি কি করতে পারবেন:</b>\n"
            "  1. <b>ডাইরেক্ট লিঙ্ক স্ক্যান:</b> 🔗 <b>CineCloud</b>, <b>HubCloud</b>, বা <b>GdFlix</b> এর লিঙ্ক পাঠান।\n"
            "  2. <b>Filter দিয়ে সিনেমা/সিরিজ খোঁজ:</b> 🔍 যেকোনো সিনেমা বা সিরিজের <i>নাম</i> লিখে পাঠান।\n"
            "  3. <b>ইনলাইন মোড:</b> যেকোনো চ্যাটে <code>@FilmGrabberAi keyword</code> লিখে খুঁজুন।\n"
            "  4. <b>অনুরোধ জানান:</b> /Required দিয়ে নতুন কন্টেন্টের অনুরোধ পাঠান।\n\n" 
            "━━━━━━━━━━━━━━\n"
            "Type /help for more info.", 
            parse_mode='HTML'
        )

# (All other command handlers remain the same as the original, as they are not the primary target of the request.)

async def setvideo_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    global VIDEO_FILE_ID_OR_LINK, VIDEO_CAPTION
    
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    file_id_or_link = None
    caption_text = None
    
    # 1. মেসেজটি রিপ্লাই করা হলে
    if update.message.reply_to_message:
        reply = update.message.reply_to_message
        
        # ভিডিও বা ডকুমেন্ট ফাইল ID খোঁজা
        if reply.video:
            file_id_or_link = reply.video.file_id
        elif reply.document and reply.document.mime_type and 'video' in reply.document.mime_type:
            file_id_or_link = reply.document.file_id
            
        caption_text = update.message.text.split(' ', 1)[1] if len(update.message.text.split()) > 1 else reply.caption
        if not caption_text:
             caption_text = "🎉 Welcome to FilmGrabberAi!"

        if file_id_or_link:
            VIDEO_FILE_ID_OR_LINK = file_id_or_link
            VIDEO_CAPTION = caption_text
            save_video_data()
            await update.message.reply_text(
                f"✅ **Start Video Set Successfully!**\n\n"
                f"**Method:** Replied to Video/Document\n"
                f"**File ID:** <code>{file_id_or_link}</code>\n"
                f"**Caption:** <i>{escape_html(caption_text)}</i>",
                parse_mode='HTML' 
            )
            return
            
    # 2. আর্গুমেন্ট থেকে পার্স করা (লিঙ্ক ও ক্যাপশন)
    if len(context.args) < 2:
        await update.message.reply_text(
            "❌ <b>Usage:</b>\n"
            "1. <b>Reply to Video/Document:</b> <code>/setvideo &lt;Caption&gt;</code> (Optional Caption)\n"
            "2. <b>With Link:</b> <code>/setvideo &lt;Link&gt; &lt;Caption&gt;</code>\n\n"
            "<b>Example:</b> <code>/setvideo https://t.me/ProModBase/4 🎉 FilmGrabberAi এ স্বাগতম!...</code>",
            parse_mode='HTML'
        )
        return

    # আর্গুমেন্ট থেকে পার্সিং
    url_candidate = context.args[0]
    caption_text = " ".join(context.args[1:])

    if is_valid_url(url_candidate):
        VIDEO_FILE_ID_OR_LINK = url_candidate
        VIDEO_CAPTION = caption_text
        save_video_data()
        await update.message.reply_text(
            f"✅ **Start Video Link Set Successfully!**\n\n"
            f"**Method:** Link from Arguments\n"
            f"**Link:** <code>{escape_html(url_candidate)}</code>\n"
            f"**Caption:** <i>{escape_html(caption_text)}</i>",
            parse_mode='HTML'
        )
        return

    await update.message.reply_text("❌ Failed to set video. Please ensure you are replying to a video/document or providing a valid URL as the first argument.", parse_mode='HTML')

async def help_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    help_text = (
        "📚 <b>FilmGrabberAi Help</b>\n"
        "━━━━━━━━━━━━━━\n"
        "✨ <b>Functionality</b>\n"
        "  1. <b>Direct Link Scan</b>: Send supported links to get direct file URLs\n"
        "  2. <b>Filter Lookup</b>: Send keywords to get pre-set content links\n"
        "  3. <b>Inline Search</b>: <code>@FilmGrabberAi &lt;keyword&gt;</code>\n"
        "  4. <b>Request Content</b>: <code>/Required &lt;Movie/Series Name&gt;</code>\n" 
        "\n"
        "🔗 <b>Supported Platforms</b>\n"
        "  • <b>Cinecloud</b> (<code>cinecloud.site</code>)\n"
        "  • <b>GdFlix</b> (<code>gdflix.pro</code>)\n"
        "  • <b>HubCloud</b> (<code>hubcloud.co</code>)\n"
        "  • <b>DriveSeed</b> (<code>driveseed.org</code>)\n"
        "\n"
        "🛠️ <b>Admin Commands:</b>\n"
        "  • /offbot (Disable bot in groups/private chat)\n" 
        "  • /onbot (Enable bot in groups/private chat)\n" 
        "  • /setvideo <code>...</code> (Set the welcome video for /start)\n" 
        "  • /setfilter <code>...</code>\n" 
        "  • /removefilter <code>&lt;keyword&gt;</code>\n"
        "  • /listfilters\n"
        "  • /clearfilters\n"
        "  • /status\n"
        "  • /checkfilters\n"
        "  • /Everyone <code>&lt;Message&gt; [Optional Image URL/Attach Photo]</code> (Broadcast to all users)\n"
        "  • <b>/OnlyOne</b> <code>&lt;User_ID&gt; &lt;Message&gt;</code>\n" 
        "\n"
        "💡 <b>/setfilter Examples:</b>\n"
        "  - <b>Movie:</b> <code>/setfilter movie \"Salaar 1\" \"Salaar (2025) 1080p\" \"https://link-to-poster.jpg\" \"Action Thriller\" '{\"1080p\": \"https://link1080\"}'</code>"
    )
    await update.message.reply_text(help_text, parse_mode='HTML')


async def onlyone_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    if len(context.args) < 2:
        await update.message.reply_text(
            "❌ <b>Usage:</b> <code>/onlyone &lt;User_ID&gt; &lt;Message&gt;</code>\n\n"
            "Example: <code>/onlyone 5844626595 \"আপনার 2022 সালের টা নাকি?\"</code>", 
            parse_mode='HTML'
        )
        return
        
    try:
        target_user_id_str = context.args[0]
        try:
            target_user_id = int(target_user_id_str)
        except ValueError:
            await update.message.reply_text(f"❌ Invalid User ID: <code>{escape_html(target_user_id_str)}</code>. Must be a number.", parse_mode='HTML')
            return
            
        message_body = " ".join(context.args[1:])
        
        if not message_body.strip():
            await update.message.reply_text("❌ The message body cannot be empty.", parse_mode='HTML')
            return

        formatted_message = f"💬 <b>Admin Message</b>\n━━━━━━━━━━━━━━\n{message_body}"

        await context.bot.send_message(
            chat_id=target_user_id,
            text=formatted_message,
            parse_mode='HTML'
        )
        
        await update.message.reply_text(
            f"✅ <b>Message Sent Successfully!</b>\n\n"
            f"➡️ <b>Sent to User ID:</b> <code>{target_user_id}</code>\n"
            f"📝 <b>Message:</b> <i>{escape_html(message_body)}</i>",
            parse_mode='HTML'
        )

    except Exception as e:
        logger.error(f"Failed to send /onlyone message to user {target_user_id_str}: {e}")
        error_msg = str(e)
        
        if 'chat not found' in error_msg.lower() or 'bot was blocked by the user' in error_msg.lower():
            await update.message.reply_text(
                f"❌ <b>Failed to Send!</b>\n\n"
                f"User ID <code>{target_user_id_str}</code> is likely incorrect, or the user has blocked the bot.",
                parse_mode='HTML'
            )
        else:
            await update.message.reply_text(f"❌ An unexpected error occurred: <code>{escape_html(error_msg)}</code>", parse_mode='HTML')


async def required_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    # This command should work in all chat types for all users
    add_user_id(update.effective_user.id)
    user = update.effective_user
    
    if not context.args:
        await update.message.reply_text(
            "📝 <b>Usage:</b> /Required &lt;Movie/Series Name&gt;\n\n"
            "Example: <code>/Required Gachiakuta S01 Ep16 এটা আপলোড করুন</code>", 
            parse_mode='HTML'
        )
        return
        
    required_text = " ".join(context.args).strip()
    
    # অ্যাডমিনদের কাছে পাঠানোর জন্য মেসেজ তৈরি
    admin_message = (
        "🚨 <b>New Content Request!</b> 🚨\n"
        "━━━━━━━━━━━━━━\n"
        f"🙋‍♂️ <b>From:</b> <a href='tg://user?id={user.id}'>{escape_html(user.full_name)}</a> (<code>{user.id}</code>)\n"
        f"📝 <b>Request:</b>\n"
        f"<code>{escape_html(required_text)}</code>\n"
        f"<b>Chat Type:</b> <i>{update.effective_chat.type}</i>" 
    )
    
    success = False
    for admin_id in ADMIN_IDS:
        try:
            await context.bot.send_message(
                chat_id=admin_id,
                text=admin_message,
                parse_mode='HTML'
            )
            success = True
        except Exception as e:
            logger.error(f"Failed to send required message to admin {admin_id}: {e}")
            
    if success:
        await update.message.reply_text(
            "✅ <b>Request Sent!</b>\n\n"
            f"আপনার অনুরোধটি <b>Admin</b>-এর কাছে পাঠানো হয়েছে: <code>{escape_html(required_text)}</code>\n"
            "Admin শীঘ্রই এটি যাচাই করে দেখবে। ধন্যবাদ!",
            parse_mode='HTML'
        )
    else:
        await update.message.reply_text("❌ Failed to send request to any admin.")

async def everyone_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return
        
    image_url = None
    broadcast_message = ""
    
    # 1. Image URL বা Photo ID খোঁজা 
    
    if update.message.photo:
        image_url = update.message.photo[-1].file_id 
        
    
    # 2. মেসেজ বা URL পার্স করা 
    if context.args:
        full_text_args = " ".join(context.args).strip()
        image_link_from_args = None
        
        temp_args = full_text_args.split()
        if temp_args:
            last_arg = temp_args[-1]
            is_img_url = is_valid_url(last_arg) and last_arg.lower().endswith(('.jpg', '.jpeg', '.png', '.webp', '.gif'))
            
            if is_img_url:
                image_link_from_args = clean_url(last_arg)
                broadcast_message = " ".join(temp_args[:-1]).strip()
            else:
                broadcast_message = full_text_args
        
        if not image_url and image_link_from_args:
            image_url = image_link_from_args


    # 3. Validation
    if not broadcast_message and not image_url:
        await update.message.reply_text(
            "❌ <b>Broadcast message or image must be provided.</b>\n\n"
            "আপনি হয় <b>ছবি অ্যাটাচ</b> করে /Everyone কমান্ড দিন, অথবা মেসেজের শেষে <b>ইমেজ লিঙ্ক</b> দিন।",
            parse_mode='HTML'
        )
        return
    elif not broadcast_message and image_url:
         broadcast_message = "New content updated! Check the latest posts."


    # 4. Final Formatting 
    formatted_message = f"""
📢 <b>ADMIN BROADCAST</b> 📢
━━━━━━━━━━━━━━

{broadcast_message}

━━━━━━━━━━━━━━
"""
    
    if '<br>' in broadcast_message or '<b>' in broadcast_message or '━━━━━━━━' in broadcast_message:
        formatted_message = broadcast_message 
    
    sent_count = 0
    failed_count = 0
    
    msg = await update.message.reply_text(f"⏳ <b>Starting Broadcast to {len(user_ids)} users...</b>", parse_mode='HTML')

    # 5. Broadcasting loop
    for user_id in list(user_ids): 
        try:
            if user_id in ADMIN_IDS and user_id == update.effective_user.id:
                 continue
                 
            if image_url:
                await context.bot.send_photo(
                    chat_id=user_id,
                    photo=image_url,
                    caption=formatted_message, 
                    parse_mode='HTML'
                )
            else:
                await context.bot.send_message(
                    chat_id=user_id,
                    text=formatted_message,
                    parse_mode='HTML'
                )
            sent_count += 1
            await asyncio.sleep(0.05) # Flood limit এড়াতে একটি ছোট ডিলে

        except Exception as e:
            logger.warning(f"Failed to send broadcast to user {user_id}: {e}")
            failed_count += 1

    # 6. ফলাফল রিপোর্ট করা
    report_message = (
        "✅ <b>Broadcast Finished!</b>\n"
        "━━━━━━━━━━━━━━\n"
        f"👥 <b>Total Users Tracked:</b> <code>{len(user_ids)}</code>\n"
        f"🟢 <b>Messages Sent:</b> <code>{sent_count}</code>\n"
        f"🔴 <b>Failed to Send:</b> <code>{failed_count}</code>"
    )
    
    await msg.edit_text(report_message, parse_mode='HTML')


async def status_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    admin_mentions = []
    for admin_id in ADMIN_IDS:
        try:
            chat = await context.bot.get_chat(admin_id)
            if chat.username:
                admin_mentions.append(f"@{chat.username}")
            else:
                admin_mentions.append(f"ID: {admin_id}")
        except:
            admin_mentions.append(f"ID: {admin_id}")
            
    video_status = "Set" if VIDEO_FILE_ID_OR_LINK else "Not Set" 
    group_mode_status = "Enabled" if GROUP_MODE_ENABLED else "Disabled" 
    
    status_text = (
        "✅ <b>FilmGrabberAi Status</b>\n"
        "━━━━━━━━━━━━━━\n"
        f"🤖 <b>Status:</b> <i>Running</i>\n"
        f"⚙️ <b>Group/Bot Mode:</b> <code>{group_mode_status}</code>\n" 
        f"🎥 <b>Welcome Video:</b> <code>{video_status}</code>\n" 
        f"📝 <b>Loaded Filters:</b> <code>{len(filters_dict)}</code>\n"
        f"👥 <b>Total Users:</b> <code>{len(user_ids)}</code>\n" 
        f"👑 <b>Admin List:</b>\n"
        f"  • " + "\n  • ".join(admin_mentions) + "\n"
        f"🕒 <b>Last Check:</b> <code>{time.strftime('%Y-%m-%d %H:%M:%S UTC')}</code>"
    )
    
    await update.message.reply_text(status_text, parse_mode='HTML')


async def check_filters_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    msg = await update.message.reply_text("⏳ <b>Starting dead link check...</b> This may take a while.", parse_mode='HTML')
    
    dead_links = []
    
    async with aiohttp.ClientSession() as session:
        for keyword, data in filters_dict.items():
            content = data['content']
            
            links_to_check = []
            
            if data['type'] == 'movie' and isinstance(content, dict):
                links_to_check = list(content.values())
            elif data['type'] == 'series' and isinstance(content, dict):
                for quality_data in content.values():
                    links_to_check.extend(list(quality_data.values()))

            for url in links_to_check:
                try:
                    headers = {"User-Agent": USER_AGENT}
                    async with session.head(url, headers=headers, timeout=DEAD_LINK_CHECKER_TIMEOUT, allow_redirects=True) as r:
                        if r.status in DEAD_LINK_STATUS_CODES:
                            dead_links.append({
                                'keyword': keyword,
                                'url': url,
                                'status': r.status,
                                'reason': r.reason
                            })
                except Exception as e:
                    dead_links.append({
                        'keyword': keyword,
                        'url': url,
                        'status': 'Error',
                        'reason': str(e)
                    })
            
            if len(dead_links) % 5 == 0:
                try:
                    await msg.edit_text(f"⏳ <b>Checking...</b>\nChecked: {len(filters_dict)} filters\nFound: {len(dead_links)} potential dead links.", parse_mode='HTML')
                except tg_error.BadRequest:
                    pass 
                await asyncio.sleep(0.5)

    if dead_links:
        report_lines = [
            "🚨 <b>DEAD LINK CHECK REPORT</b> 🚨",
            "━━━━━━━━━━━━━━\n"
        ]
        for item in dead_links:
            report_lines.append(f"❌ <b>{escape_html(item['keyword'])}</b> (<code>{item['status']}</code>: {escape_html(item['reason'])})")
            report_lines.append(f"   Link: <code>{escape_html(item['url'])[:50]}...</code>\n")
            
        report = "\n".join(report_lines)
        
        if len(report) > 4096:
            await msg.edit_text(f"🚨 <b>DEAD LINK CHECK REPORT</b> 🚨\nFound {len(dead_links)} dead links. Report is too long, sending in parts.", parse_mode='HTML')
            for part in [report[i:i+4000] for i in range(0, len(report), 4000)]:
                await update.message.reply_text(part, parse_mode='HTML')
        else:
            await msg.edit_text(report, parse_mode='HTML')
    else:
        await msg.edit_text("✅ <b>All links in filters checked!</b> No dead links found.", parse_mode='HTML')

async def set_filter(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    if not context.args or len(context.args) < 6: 
        await update.message.reply_text(
            "❌ Usage: <code>/setfilter &lt;type&gt; &lt;keyword&gt; &lt;Title (Text)&gt; &lt;Image_URL&gt; &lt;Description (Text)&gt; &lt;JSON Content&gt;</code>\n\n"
            "<b>Types:</b> <code>movie</code> or <code>series</code>\n\n"
            "💡 <b>Movie Example:</b> <code>/setfilter movie \"Predator\" \"Full Title\" \"https://image.url/poster.jpg\" \"Action Movie\" '{\"480p\": \"url1\"}'</code>",
            parse_mode='HTML'
        )
        return

    try:
        full_text = update.message.text.split(' ', 1)[1]
        
        data_type_match = re.match(r'^(movie|series)\s+', full_text, re.IGNORECASE)
        if not data_type_match:
            await update.message.reply_text("❌ Invalid type. Must be <code>movie</code> or <code>series</code>.", parse_mode='HTML')
            return
            
        data_type = data_type_match.group(1).lower()
        content_part = full_text[len(data_type_match.group(0)):].strip()

        args = shlex.split(content_part)
        
        if len(args) < 5:
             await update.message.reply_text("❌ Keyword, Title, Image URL, Description, or Content (JSON) is missing. Please check the format.", parse_mode='HTML')
             return

        keyword = args[0]
        display_title = args[1]
        image_url = args[2] 
        description = args[3] 
        content_body = args[4]
        
        if add_filter(keyword, data_type, display_title, image_url, description, content_body):
            await update.message.reply_text(
                f"✅ Filter added successfully!\n\n"
                f"🏷️ <b>Type:</b> <code>{data_type.upper()}</code>\n"
                f"🔑 <b>Keyword:</b> <code>{escape_html(keyword)}</code>\n"
                f"🎬 <b>Display Title:</b> <code>{escape_html(display_title)}</code>\n"
                f"🖼️ <b>Image URL:</b> <code>{escape_html(image_url)}</code>\n"
                f"📝 <b>Description:</b> <i>{escape_html(description)}</i>\n"
                f"📝 <b>Content Stored:</b>\n"
                f"<code>{escape_html(content_body[:400] + '...' if len(content_body) > 400 else content_body)}</code>",
                parse_mode='HTML'
            )
        else:
            await update.message.reply_text(f"❌ Failed to add filter. Check if the <b>JSON format</b> is correct for a {data_type} filter.", parse_mode='HTML')
            
    except Exception as e:
        logger.error(f"Error in set_filter: {e}")
        await update.message.reply_text(f"❌ Error adding filter. Please check the format. Error: {escape_html(str(e))}", parse_mode='HTML')

async def remove_filter_cmd(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    if not context.args:
        await update.message.reply_text("❌ Usage: /removefilter <keyword>")
        return

    try:
        full_text = " ".join(context.args)
        if full_text.startswith('"') and full_text.endswith('"'):
            keyword = full_text.strip('"')
        else:
            keyword = full_text

        filter_data = find_filter_by_keyword(keyword)
        
        if filter_data:
            if remove_filter(keyword):
                await update.message.reply_text(f"✅ Filter '<code>{escape_html(filter_data['keyword'])}</code>' removed successfully!", parse_mode='HTML')
            else:
                await update.message.reply_text(f"❌ Error removing filter '{escape_html(keyword)}'", parse_mode='HTML')
        else:
            await update.message.reply_text(f"❌ Filter '<code>{escape_html(keyword)}</code>' not found.", parse_mode='HTML')
                
    except Exception as e:
        logger.error(f"Error in remove_filter_cmd: {e}")
        await update.message.reply_text("❌ Error removing filter. Use: /removefilter \"keyword\"", parse_mode='HTML')

async def list_filters(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    if not filters_dict:
        await update.message.reply_text("📝 No filters set yet.", parse_mode='HTML')
        return

    filters_list = []
    for i, data in enumerate(filters_dict.values(), 1):
        content_preview = str(data['content'])
        title_display = data.get('title', 'N/A')
        image_display = data.get('image_url', 'N/A')[:20] + '...'
        desc_display = data.get('description', 'N/A')
        filters_list.append(f"{i}. 🔑 <b>{escape_html(data['keyword'])}</b> (Type: {data.get('type', 'N/A').upper()})\n   🎬 Title: <i>{escape_html(title_display)}</i>\n   🖼️ Image: <code>{escape_html(image_display)}</code>\n   📝 Desc: <i>{escape_html(desc_display)}</i>\n   📝 Content: <code>{escape_html(content_preview[:50])}...</code>\n") 

    message = "📋 <b>All Filters:</b> (Total: {}) \n\n".format(len(filters_dict)) + "\n".join(filters_list)
    
    if len(message) > 4096:
        for part in [message[i:i+4096] for i in range(0, len(message), 4096)]:
            await update.message.reply_text(part, parse_mode='HTML')
    else:
        await update.message.reply_text(message, parse_mode='HTML')

async def clear_filters(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id not in ADMIN_IDS:
        await update.message.reply_text("❌ You are not authorized to use this command.")
        return

    global filters_dict
    count = len(filters_dict)
    filters_dict = {}
    save_filters()
    
    await update.message.reply_text(f"✅ All {count} filters have been cleared!")

def create_quality_menu(keyword, data_type, quality_data):
    keyboard = []
    qualities = list(quality_data.keys())
    
    # Sort qualities numerically
    def sort_key(q):
        match = re.search(r'\d+', q.replace('p', ''))
        return int(match.group(0)) if match else 0

    qualities = sorted(qualities, key=sort_key)

    row = []
    for quality in qualities:
        callback_data = f"{data_type}|{keyword}|{quality}"
        row.append(InlineKeyboardButton(f"[{quality}]", callback_data=callback_data))
        
        if len(row) == 3: 
            keyboard.append(row)
            row = []
            
    if row:
        keyboard.append(row)
        
    return InlineKeyboardMarkup(keyboard)

def create_episode_menu(series_keyword, selected_quality, episode_data, page=1):
    keyboard = []
    
    # Sort episodes to ensure correct pagination order
    episodes = list(episode_data.keys())
    
    def sort_episode_key(ep):
        # Attempt to extract episode number (e.g., Ep 10, S01 Ep10)
        match = re.search(r'\d+$', ep) 
        if match:
             return int(match.group(0))
        # For non-standard episodes, sort alphabetically
        return ep.lower() 

    sorted_episodes = sorted(episodes, key=sort_episode_key)
    
    # Pagination Logic
    total_episodes = len(sorted_episodes)
    total_pages = ceil(total_episodes / EPISODES_PER_PAGE)
    page = max(1, min(page, total_pages)) # Clamp page number
    
    start_index = (page - 1) * EPISODES_PER_PAGE
    end_index = min(page * EPISODES_PER_PAGE, total_episodes)
    
    episodes_for_page = sorted_episodes[start_index:end_index]
    
    # Create Episode Buttons
    row = []
    for episode in episodes_for_page:
        callback_data = f"series|{series_keyword}|{selected_quality}|{episode}"
        row.append(InlineKeyboardButton(f"[{episode}]", callback_data=callback_data))
        
        if len(row) == 4: 
            keyboard.append(row)
            row = []
            
    if row:
        keyboard.append(row)
    
    # Navigation Buttons (Previous/Next)
    nav_row = []
    if page > 1:
        # Callback: series|keyword|quality|page_prev|current_page
        nav_row.append(InlineKeyboardButton("⬅️ Previous Page", callback_data=f"series|{series_keyword}|{selected_quality}|page_prev|{page}"))
    
    if page < total_pages:
        # Callback: series|keyword|quality|page_next|current_page
        nav_row.append(InlineKeyboardButton("➡️ Next Page", callback_data=f"series|{series_keyword}|{selected_quality}|page_next|{page}"))
        
    if nav_row:
        keyboard.append(nav_row)
        
    # Back to Quality Button
    keyboard.append([InlineKeyboardButton("⬅️ Back to Quality", callback_data=f"series|{series_keyword}|back_quality")])
        
    return InlineKeyboardMarkup(keyboard), page, total_pages

# NEW: Helper function for handling multiple filter matches
def create_duplicate_name_message(matching_filters):
    message = "⚠️ <b>Multiple Matches Found!</b>\n\n"
    message += "আপনার ইনপুটের সাথে একাধিক কন্টেন্টের নাম মিলে গেছে।\n"
    message += "দয়া করে নিচের তালিকা থেকে আপনার **পছন্দসই নামটি হুবহু কপি** করে আবার পাঠান:\n\n"
    
    # Use pre-formatted code block for easy copy (using filter_data['keyword'] - the full name)
    for filter_data in matching_filters:
        message += f"🔑 <code>{escape_html(filter_data['keyword'])}</code>\n"
        
    message += "\n━━━━━━━━━━━━━━\n"
    message += "<i>উদাহরণ:</i> ধরুন আপনি Harry Potter লিখেছেন। তখন তালিকায় যদি দেখায় 'Harry Potter and the Goblet of Fire' 'Harry Potter and the Half-Blood Prince' 'তাহলে আপনি যে মুভিটি চান, সেটার নাম তালিকা থেকে কপি করে আবার বটে পাঠাতে হবে যেমন: আপনি যদি Goblet of Fire চান, তবে 'Harry Potter and the Goblet of Fire কপি করে পাঠান'"
    
    return message


async def _send_filter_menu_for_start(update: Update, matching_filter):
    message = update.message if update.message else update.callback_query.message
    
    keyword = matching_filter['keyword']
    data_type = matching_filter.get('type')
    content_data = matching_filter['content']
    display_title = matching_filter.get('title', keyword)
    image_url = matching_filter.get('image_url') 
    description = matching_filter.get('description', '')

    if not content_data or not isinstance(content_data, dict):
         await message.reply_text(f"❌ Filter for <b>{escape_html(keyword)}</b> has invalid or empty JSON data.", parse_mode='HTML')
         return
             
    if data_type == 'movie':
        caption_text = (
            f"🎬 <b>{escape_html(display_title)}</b>\n\n"
            f"<i>{escape_html(description)}</i>\n\n"
            f"<b>Select Quality:</b>"
        )
    elif data_type == 'series':
         caption_text = (
            f"📺 <b>{escape_html(display_title)}</b>\n\n"
            f"<i>{escape_html(description)}</i>\n\n"
            f"<b>Select Quality:</b>"
        )
    else:
        await message.reply_text(f"❌ Invalid filter type for {escape_html(keyword)}.", parse_mode='HTML')
        return
        
    reply_markup = create_quality_menu(keyword, data_type, content_data)
    
    # --- ছবিসহ মেসেজ পাঠানো ---
    if image_url and is_valid_url(image_url):
        try:
            await message.reply_photo(
                photo=image_url,
                caption=caption_text, 
                reply_markup=reply_markup, 
                parse_mode='HTML'
            )
        except Exception as e:
            logger.error(f"Failed to send photo for filter {keyword}: {e}")
            await message.reply_text(caption_text, reply_markup=reply_markup, parse_mode='HTML')
    else:
        await message.reply_text(caption_text, reply_markup=reply_markup, parse_mode='HTML')

async def _edit_message_content(query: Update.callback_query, text: str, reply_markup: InlineKeyboardMarkup = None):
    """
    Tries to edit message caption first (for photos), then falls back to editing text.
    """
    try:
        await query.edit_message_caption(caption=text, reply_markup=reply_markup, parse_mode='HTML')
        
    except tg_error.BadRequest as e:
        error_msg = str(e)
        if "Message is not modified" in error_msg:
             return
        if "can't edit message with no text" in error_msg.lower() or "there is no caption in the message to edit" in error_msg.lower() or "not a photo" in error_msg.lower():
            try:
                await query.edit_message_text(text=text, reply_markup=reply_markup, parse_mode='HTML')
                
            except tg_error.BadRequest as e2:
                 if "Message is not modified" in str(e2):
                     return
                 logger.error(f"Final error editing message text/caption: {e2}")
                 pass 
        else:
             logger.error(f"Error editing message caption: {e}")
             pass 


async def handle_filter_callback(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    
    try:
        data_parts = query.data.split('|')
        action_type = data_parts[0]
        
        # NOTE: select_item and select_menu logic removed as per user request to handle duplicate names with copyable text.
        
        # --- Regular Quality/Episode Selection Handling ---
        data_type = data_parts[0]
        keyword = data_parts[1] 
        action = data_parts[2] # Quality name or 'back_quality' or 'page_prev' or 'page_next'
        
        filter_data = find_filter_by_keyword(keyword)
        
        if not filter_data or filter_data.get('type') != data_type:
            await _edit_message_content(query, text=f"❌ {data_type.capitalize()} data not found or invalid format. Keyword: {escape_html(keyword)}")
            return

        content_data = filter_data['content']
        display_title = filter_data.get('title', keyword) 
        
        # --- Back Button Handling ---
        if action == 'back_quality':
            reply_text = f"🎬 <b>{escape_html(display_title)}</b>\n\n<b>Select Quality:</b>" if data_type == 'movie' else f"📺 <b>{escape_html(display_title)}</b>\n\n<b>Select Quality:</b>"
            reply_markup = create_quality_menu(keyword, data_type, content_data)
            
            await _edit_message_content(query, reply_text, reply_markup)
            return

        
        # --- Series Pagination Handling ---
        if data_type == 'series':
            selected_quality = data_parts[2]
            episode_data = content_data.get(selected_quality)
            
            if not episode_data:
                 await _edit_message_content(query, text=f"❌ No episodes found for {escape_html(display_title)} at {escape_html(selected_quality)}.")
                 return

            if len(data_parts) == 5 and data_parts[3] in ['page_prev', 'page_next']:
                
                current_page = int(data_parts[4])
                target_page = current_page - 1 if data_parts[3] == 'page_prev' else current_page + 1
                
                reply_text = f"📺 <b>{escape_html(display_title)} [{escape_html(selected_quality)}]</b>\n\n<b>Select Episode (Page {target_page}):</b>"
                reply_markup, final_page, total_pages = create_episode_menu(keyword, selected_quality, episode_data, page=target_page)
                
                # Update page number in the caption to reflect the current view
                reply_text = f"📺 <b>{escape_html(display_title)} [{escape_html(selected_quality)}]</b>\n\n<b>Select Episode (Page {final_page}/{total_pages}):</b>"
                
                await _edit_message_content(query, reply_text, reply_markup)
                return
            
            # If no page action is specified, it's either quality selection or episode selection
            
            if len(data_parts) == 3: 
                # Quality selected (Show first page of episodes)
                selected_quality = action
                
                reply_markup, final_page, total_pages = create_episode_menu(keyword, selected_quality, episode_data, page=1)
                
                reply_text = f"📺 <b>{escape_html(display_title)} [{escape_html(selected_quality)}]</b>\n\n<b>Select Episode (Page {final_page}/{total_pages}):</b>"
                
                await _edit_message_content(query, reply_text, reply_markup)
                return
                
            elif len(data_parts) == 4:
                # Episode selected (Show final link)
                episode_name = data_parts[3]
                direct_link = episode_data.get(episode_name)
                
                if not direct_link:
                    await _edit_message_content(query, text=f"❌ Download link not found for {escape_html(display_title)} - {escape_html(episode_name)} [{escape_html(selected_quality)}].")
                    return
                
                reply_text = (
                    f"🔗 <b>{escape_html(display_title)} {escape_html(episode_name)} [{escape_html(selected_quality)}]</b>\n"
                    "━━━━━━ • 📥 • ━━━━━━\n"
                    f"⬇️ <b>Download Link:</b>\n"
                    f"<code>{escape_html(direct_link)}</code>\n\n"
                    "<i>Click the link to start the download.</i>"
                )
                
                copy_button = InlineKeyboardButton("🔗 Copy Link", url=f"https://t.me/share/url?url={direct_link}")
                # Back button should go back to the episode page the user was on (if we stored it, but for simplicity, go to page 1)
                back_button = InlineKeyboardButton("⬅️ Back to Episodes", callback_data=f"{data_type}|{keyword}|{selected_quality}")
                
                reply_markup = InlineKeyboardMarkup([[copy_button], [back_button]])
                
                await _edit_message_content(query, reply_text, reply_markup)
                return
            
        # --- Movie Handling (Direct Link on Quality Click) ---
        elif data_type == 'movie':
            selected_quality = action
            direct_link = content_data.get(selected_quality)
            
            if not direct_link:
                await _edit_message_content(query, text=f"❌ Download link not found for <b>{escape_html(display_title)}</b> at {escape_html(selected_quality)}.")
                return

            reply_text = (
                f"🔗 <b>{escape_html(display_title)} [{escape_html(selected_quality)}]</b>\n"
                "━━━━━━ • 📥 • ━━━━━━\n"
                f"⬇️ <b>Download Link:</b>\n"
                f"<code>{escape_html(direct_link)}</code>\n\n"
                "<i>Click the link to start the download.</i>"
            )
            
            copy_button = InlineKeyboardButton("🔗 Copy Link", url=f"https://t.me/share/url?url={direct_link}")
            back_button = InlineKeyboardButton("⬅️ Back to Quality", callback_data=f"{data_type}|{keyword}|back_quality")
            
            reply_markup = InlineKeyboardMarkup([[copy_button], [back_button]])
            
            await _edit_message_content(query, reply_text, reply_markup)
            
            
    except Exception as e:
        logger.error(f"Error in handle_filter_callback: {e}")
        try:
             await query.answer(f"❌ An error occurred: {str(e)}", show_alert=True)
        except Exception:
             logger.warning("Could not answer callback query after failure.")

@force_join_check
async def scan_link(update: Update, context: ContextTypes.DEFAULT_TYPE):
    input_text = update.message.text.strip()
    user_id = update.effective_user.id
    chat_type = update.effective_chat.type
    
    add_user_id(user_id) 
    
    # 1. Check for filter match first
    matching_result = get_matching_filter(input_text)
    
    if matching_result:
        
        # Multiple Matches (New copyable text handling)
        if isinstance(matching_result, list) and len(matching_result) > 1:
            
            reply_text = create_duplicate_name_message(matching_result)
            await update.message.reply_text(reply_text, parse_mode='HTML')
            return
            
        # Single Match (Regular Menu)
        elif isinstance(matching_result, dict):
            await _send_filter_menu_for_start(update, matching_result)
            return

    # 2. If not a filter match, check if it's a valid URL for scanning
    
    clean_input_text = clean_url(input_text)

    if not clean_input_text.startswith("http") or not is_valid_url(clean_input_text):
        # If not a link and not a filter, silently ignore in groups to avoid spam, 
        # but reply in private chat.
        if chat_type == update.effective_chat.PRIVATE:
            # Note: The force_join_check decorator handles the response if a user is not joined.
            # If the user is joined, we reply with this message.
            await update.message.reply_text("❌ <i>No matching keyword found and input is not a valid URL.</i>", parse_mode='HTML')
        return

    # 3. Rate Limit and Scanning Logic
    if user_id in scanning_users:
        await update.message.reply_text("⏳ <b>Please wait!</b> Your previous link is still being processed. Wait for the result before sending a new link.", parse_mode='HTML')
        return
    
    if user_id not in ADMIN_IDS:
        allowed, reason = update_and_check_rate_limit(user_id)
        if not allowed:
            await update.message.reply_text(reason, parse_mode='HTML')
            return
        
    scanning_users.add(user_id) 
    
    msg = await update.message.reply_text(
        "⏳ <b>Scanning link...</b>\n\n<i>Initial Check...</i>", 
        parse_mode='HTML'
    )
    
    try:
        result, scanner_type = await universal_scan(clean_input_text, msg)
            
    except Exception as e:
        logger.error(f"Error during scan for {clean_input_text}: {e}")
        error_msg = str(e)
        
        await msg.edit_text(
            f"❌ <i>An error occurred during scanning!</i>\n\n"
            f"<b>Error Details:</b>\n"
            f"<code>{escape_html(error_msg)}</code>", 
            parse_mode='HTML'
        )
        return
    finally:
        if user_id in scanning_users:
            scanning_users.remove(user_id) 

    # 4. Handle scan results
    if result:
        result_lines = result.splitlines()
        final_url_line = clean_url(result_lines[0]) 
        
        # Add the deletion warning to the response text
        delete_warning = f"⚠️ <b>Note:</b> এই লিঙ্কটি <b>{LINK_DELETE_TIMEOUT_SECONDS // 60} মিনিট</b> পর স্বয়ংক্রিয়ভাবে মুছে ফেলা হবে। দয়া করে এর আগেই ডাউনলোড করে নিন।"
        
        response_text = (
            f"🔗 <b>Direct Link Found!</b>\n\n"
            f"<b>{escape_html(scanner_type)} Scanner Result:</b>\n"
            f"🔗 <code>{escape_html(final_url_line)}</code>\n" 
            f"{result_lines[-2]}\n"
            f"{result_lines[-1]}\n"
            f"\n⚡ <b>Source:</b> <i>Live Scan</i>\n"
            f"━━━━━━━━━━━━━━\n"
            f"{delete_warning}"
        )
        
        copy_button = InlineKeyboardButton("🔗 Copy Link", url=f"https://t.me/share/url?url={final_url_line}")
        reply_markup = InlineKeyboardMarkup([[copy_button]])
        
        final_msg = await msg.edit_text(response_text, parse_mode='HTML', reply_markup=reply_markup)
        
        # NEW: Schedule the message deletion
        context.job_queue.run_once(
            delete_link_message_job,
            LINK_DELETE_TIMEOUT_SECONDS,
            data={'chat_id': final_msg.chat_id, 'message_id': final_msg.message_id}
        )
        logger.info(f"Scheduled deletion for message {final_msg.message_id} in chat {final_msg.chat_id} in {LINK_DELETE_TIMEOUT_SECONDS} seconds.")

    else:
        await msg.edit_text("❌ <i>Could not find a direct link. The link might be invalid or the file is not hosted on supported platforms.</i>", parse_mode='HTML')

# Inline Query Handler (No change)
async def inline_query(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.inline_query.query
    results = []

    if not query:
        return

    matching_result = get_matching_filter(query)
    
    if isinstance(matching_result, list):
        # For inline, just show the most relevant match for simplicity (longest keyword)
        matching_filter = sorted(matching_result, key=lambda x: len(x['keyword']), reverse=True)[0]
        
    elif isinstance(matching_result, dict):
        matching_filter = matching_result
    else:
        return

    keyword = matching_filter['keyword']
    data_type = matching_filter.get('type', 'Content')
    display_title = matching_filter.get('title', keyword)
    image_url = matching_filter.get('image_url')
    description = matching_filter.get('description', '')
    
    if data_type == 'movie':
        content_text = f"🎬 <b>{escape_html(display_title)}</b>\n\n<i>Find the download links inside the bot.</i>"
        reply_markup = InlineKeyboardMarkup([[
            InlineKeyboardButton("➡️ Get Download Links", url=f"t.me/{context.bot.username}?start={keyword}")
        ]])
        
    elif data_type == 'series':
        content_text = f"📺 <b>{escape_html(display_title)}</b>\n\n<i>Find the episode links inside the bot.</i>"
        reply_markup = InlineKeyboardMarkup([[
            InlineKeyboardButton("➡️ Get Episode Links", url=f"t.me/{context.bot.username}?start={keyword}")
        ]])
    else:
        return

    results.append(
        InlineQueryResultArticle(
            id=str(uuid.uuid4()),
            title=display_title,
            input_message_content=InputTextMessageContent(content_text, parse_mode='HTML'),
            description=f"Type: {data_type.upper()}. {description[:50]}...",
            thumb_url=image_url if image_url and is_valid_url(image_url) else None,
            reply_markup=reply_markup
        )
    )

    await update.inline_query.answer(results, cache_time=10)

def main():
    load_filters()
    load_user_data() 
    load_video_data() 
    load_bot_settings() 
    
    app = ApplicationBuilder().token(BOT_TOKEN).build()
    
    # Command handlers
    app.add_handler(CommandHandler("start", start)) 
    app.add_handler(CommandHandler("help", help_cmd)) 
    
    # Admin Command handlers
    app.add_handler(CommandHandler("offbot", offbot_cmd, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("onbot", onbot_cmd, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("status", status_cmd, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("checkfilters", check_filters_cmd, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("setfilter", set_filter, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("removefilter", remove_filter_cmd, filters=filters.User(ADMIN_IDS)))
    app.add_handler(CommandHandler("listfilters", list_filters, filters=filters.User(ADMIN_IDS)))
    app.add_handler(CommandHandler("clearfilters", clear_filters, filters=filters.User(ADMIN_IDS)))
    app.add_handler(CommandHandler("Everyone", everyone_cmd, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("OnlyOne", onlyone_cmd, filters=filters.User(ADMIN_IDS))) 
    app.add_handler(CommandHandler("setvideo", setvideo_cmd, filters=filters.User(ADMIN_IDS))) 

    # User Command handler
    app.add_handler(CommandHandler("Required", required_cmd)) 
    
    # Inline Query Handler
    app.add_handler(InlineQueryHandler(inline_query))
    
    # Callback query handler
    # NOTE: Pattern updated to remove 'select_item|select_menu|' since that logic is removed.
    app.add_handler(CallbackQueryHandler(handle_filter_callback, pattern='^(movie|series)\|'))
    
    # Message handler for scanning and general text
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, scan_link))
    
    # Background job for cleanup
    app.job_queue.run_repeating(
        lambda context: asyncio.create_task(cleanup_user_rate_limits()),
        interval=24 * 3600, 
        first=60
    )
    
    logger.info(f"🤖 FilmGrabberAi is running... (Admin IDs: {ADMIN_IDS})")
    logger.info(f"📝 Loaded {len(filters_dict)} filters")
    app.run_polling()

if __name__ == "__main__":
    if not os.path.exists(FILTERS_FILE):
        with open(FILTERS_FILE, 'w', encoding='utf-8') as f:
            f.write('{}')
            
    if not os.path.exists(USER_DATA_FILE):
        with open(USER_DATA_FILE, 'w') as f:
            f.write('{"user_ids": []}')
            
    if not os.path.exists(VIDEO_DATA_FILE):
        with open(VIDEO_DATA_FILE, 'w', encoding='utf-8') as f:
            f.write('{"file_id_or_link": null, "caption": null}')
            
    # NEW: Create bot_settings.json if it doesn't exist
    if not os.path.exists(BOT_SETTINGS_FILE):
        with open(BOT_SETTINGS_FILE, 'w') as f:
            f.write('{"group_mode_enabled": true}')
            
    main()
    
