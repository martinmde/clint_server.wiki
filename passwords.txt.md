The passwords.txt looks like that:

**mac1rt  hash  hashed_password_for_mac1rt**\
**fle7rt  hash  hashed_password_for_fle7rt**\
**rtf3eea nohash  new_unhashed_password_for_rtf3eaa**\
**(none) (none) (none)**

"(none) (none) (none)" tells the reader to stop reading passwords

The keywords "hash" and "nohash" tell that the password\
is stored in hashed format or in plain ASCII.  \
"nohash" is used only for the first authenticitation for a new \
user. As soon as the new user has authenticated, the new user \
is asked for a new password which is then stored in hashed format.

