``#--Here we will trying to make an automation testing website by using selenium webdriver by using https://www.facebook.com/ as an example--#

from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.common.keys import Keys
from selenium.webdriver.support.ui import Select
from selenium.common.exceptions import NoSuchElementException
from selenium.common.exceptions import NoAlertPresentException
import unittest, time

class TestFacebook(unittest.TestCase):
    def setUp(self):
        self.driver = webdriver.Chrome()
        self.driver.implicitly_wait(30)
        self.base_url = "https://www.google.com"
        self.verificationErrors = []
        self.accept_next_alert = True
    def testfacebooklogin(self):
        driver = self.driver
        #-- Getting into facebook website --#
        driver.get("https://www.facebook.com/")
        time.sleep(5)
        #-- Getting element in personal data on facebook --#
        driver.find_element_by_id("email").click()
        driver.find_element_by_id("email").send_keys("Your Email")
        driver.find_element_by_id("pass").click()
        driver.find_element_by_id("pass").send_keys("Your Password")
        driver.find_element_by_id("u_0_2").click()
        #-- Time.sleep() here just to make sure you see the input,
        #-- Sometimes we need it to wait the page until it fully load
        time.sleep(10)


    def tearDown(self):
        self.driver.quit()
        self.assertEqual([], self.verificationErrors)

if __name__ == "__main__":
    unittest.main()
