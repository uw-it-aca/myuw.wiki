If your tests fail with:

    Traceback (most recent call last):
      File "/home/ezturner/virtualenvs/myuw/myuw/test/api/emaillist.py", line 152, in test_primary_instructor_secondary_post
        self.assertEquals(resp.status_code, 200)
   AssertionError: 543 != 200

Add this to your settings.py: 

    MAILMAN_COURSEREQUEST_RECIPIENT = ""
