cupidcr4wl currently implements multiple command line arguments.

1) To see all cupidcr4wl command line arguments:

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py -h``` or ```python3 cc.py --help```

```
usage: cc.py [-h] [-p PHONENUMBER] [-u USERNAME] [--export-results] [--debug]
             [--username-sites] [--phone-number-sites]

A tool for checking if a username or phone number exists across various adult content
platforms.

options:
  -h, --help            show this help message and exit
                        
  -p PHONENUMBER        Enter a phone number or multiple phone numbers (separated by commas)
                        to search.
                        
  -u USERNAME           Enter a username or multiple usernames (separated by commas) to
                        search.
                        
  --export-results      Search results will be exported to a text file named
                        'cc_results.txt' in the current working directory.
                        
  --debug               Debug mode shows all results, HTTP response codes,
                        check_text/not_found_text matches, timeouts, and errors for each
                        site checked.
                        
  --username-sites      Prints all sites that cupidcr4wl will search by username.
                        
  --phone-number-sites  Prints all sites that cupidcr4wl will search by phone number.
```
2) To perform a search of a username:

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py -u username```

>Due to how different platforms structure their URL parameters it is recommended to run your target username in multiple different variations. E.g., ```janedoe``` ```jane_doe``` ```jane-doe``` ```jdoe```

3) To perform a search of multiple usernames simultaneously separate them by commas (with no spaces):

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py -u username1,username2,username3```

To perform a search of a phone number:

&nbsp;&nbsp;&nbsp;&nbsp; ```python3 cc.py -p 1234567890```

>Due to how different platforms structure their URL parameters it is recommended to run your target username in multiple different variations. E.g., ```'123 456-7890'``` ```1234567890``` ```123-456-7890```

4) To perform a search of multiple phone numbers simultaneously separate them by commas (with no spaces):

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py -p '123 456-7890',1234567890,123-456-7890```

5) To export a copy of the search results to a text file named 'cc_results.txt' in the current working directory:

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py -u username --export-results```

6) To view a list of all sites that cupidcr4wl will search by username:

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py --username-sites```

7) To view a list of all sites that cupidcr4wl will search by phone number:

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py --phone-number-sites```


7) To run cupidcr4wl in debug mode to test for false positives/negatives:

&nbsp;&nbsp;&nbsp;&nbsp;```python3 cc.py -u username --debug```

When using the --debug argument, a few things will happen.

![debug](https://github.com/user-attachments/assets/6f7a2f6c-2d3b-435e-94e7-71f332afd7f4)

1. All results will be displayed:

&nbsp;&nbsp;&nbsp;&nbsp; - Account found results

&nbsp;&nbsp;&nbsp;&nbsp; - Possible account found results

&nbsp;&nbsp;&nbsp;&nbsp; - No account found

&nbsp;&nbsp;&nbsp;&nbsp; - Errors

&nbsp;&nbsp;&nbsp;&nbsp; - Timeouts

2. HTTP response codes

3. Results of matched ```check_text``` or ```not_found_text```

This allows a user to check for accuracy by dissecting the exact reason cupidcr4wl categorized the account result the way it did (found, not found, possibly found).

By default, cupidcr4wl will only display "Account found" and "Possible account found" results. If no account was found, a request resulted in a timeout, or a response code other than 200 was received it will not be displayed. The --debug argument allows the user to see all aforementioned information. This is done intentionally to reduce the "spaminess" of the results.