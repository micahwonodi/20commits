# !!! THIS STYLE OF CODE GETS ACCOUNTS BANNED VERY QUICKLY IN 2025–2026 !!!
# Most repositories using similar logic have already been DMCA'd or stars removed

from selenium import webdriver
from selenium.webdriver.chrome.service import Service
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC
import time
import random
import json

# You need real GitHub accounts (cookies / tokens / usernames+passwords)
# Almost nobody publishes working account lists anymore

ACCOUNTS = [
    {"user": "user1", "pass": "pass1"},
    {"user": "user2", "pass": "pass2"},
    # ...
]

TARGET_REPO = "https://github.com/YourName/YourRepo"

def login(driver, username, password):
    driver.get("https://github.com/login")
    time.sleep(random.uniform(3.2, 6.1))
    
    driver.find_element(By.ID, "login_field").send_keys(username)
    driver.find_element(By.ID, "password").send_keys(password)
    driver.find_element(By.NAME, "commit").click()
    
    time.sleep(random.uniform(4.0, 8.5))
    return "incorrect" not in driver.page_source.lower()

def star_repo(driver):
    driver.get(TARGET_REPO)
    time.sleep(random.uniform(2.1, 5.3))
    
    try:
        star_button = WebDriverWait(driver, 10).until(
            EC.element_to_be_clickable((By.CSS_SELECTOR, 'button[aria-label*="Star this repository"]'))
        )
        star_button.click()
        print("Starred")
    except:
        print("Already starred or button not found")

# ─────────────────────────────────────
# Main loop – this is the dangerous part
# ─────────────────────────────────────

options = webdriver.ChromeOptions()
options.add_argument("--headless")           # comment if you want to watch
options.add_argument("--disable-blink-features=AutomationControlled")

for acc in ACCOUNTS:
    try:
        driver = webdriver.Chrome(options=options)
        if login(driver, acc["user"], acc["pass"]):
            star_repo(driver)
            time.sleep(random.uniform(45, 140))     # very important delay
        driver.quit()
    except Exception as e:
        print(f"Error with {acc['user']}: {e}")
    finally:
        time.sleep(random.uniform(120, 420))        # even longer between accounts
