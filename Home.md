# Wiki TgBash


**TgBash** is a opensource based [telegram-bot-bash](https://github.com/topkecleon/telegram-bot-bash) **_¿Why bash?_** Because it's really simple to create a telegram bot. The original code is of [Topkecleon](https://github.com/topkecleon) and the code developers of TgBash [Ignacio](https://github.com/iicc1)([@iicc1](http://telegram.me/iicc1)) and [Harry](https://github.com/jarriztg)([@jarriz](http://telegram.me/jarriz))





## Index

* [Creating a bot](https://github.com/iicc1/TgBash/wiki#creating-a-bot)
* [Receive data](https://github.com/iicc1/TgBash/wiki#receive-data)
* [Usage](https://github.com/iicc1/TgBash/wiki#usage)
 * [messages](https://github.com/iicc1/TgBash/wiki#messages)
 * [files](https://github.com/iicc1/TgBash/wiki#files)
 * [locations and venues](https://github.com/iicc1/TgBash/wiki#locations-and-venues)
 * [forwards](https://github.com/iicc1/TgBash/wiki#forwards)
 * [actions](https://github.com/iicc1/TgBash/wiki#actions)
 * [keyboards](https://github.com/iicc1/TgBash/wiki#keyboards)
 * [inline queries](https://github.com/iicc1/TgBash/wiki#inline-queries)
 * [inline keyboards](https://github.com/iicc1/TgBash/wiki#inline-keyboards)
* [Entries](https://github.com/iicc1/TgBash/wiki#entries)
* [Available commands](https://github.com/iicc1/TgBash/wiki#available-commands)
* [Uses of bot.sh](https://github.com/iicc1/TgBash/wiki#uses-of-botsh)

--
--

## Creating a bot

1. Message [@botfather](https://telegram.me/botfather) with the following
text: `/newbot`
   If you don't know how to message by username, click the search
field on your Telegram app and type `@botfather`, you should be able
to initiate a conversation. Be careful not to send it to the wrong
contact, because some users has similar usernames to `botfather`.

   ![botfather initial conversation](http://i.imgur.com/aI26ixR.png)

2. @botfather replies with `Alright, a new bot. How are we going to
call it? Please choose a name for your bot.`

3. Type whatever name you want for your bot.

4. @botfather replies with `Good. Now let's choose a username for your
bot. It must end in `bot`. Like this, for example: TetrisBot or
tetris_bot.`

5. Type whatever username you want for your bot, minimum 5 characters,
and must end with `bot`. For example: `telesample_bot`

6. @botfather replies with:

    Done! Congratulations on your new bot. You will find it at
telegram.me/telesample_bot. You can now add a description, about
section and profile picture for your bot, see /help for a list of
commands.

    Use this token to access the HTTP API:
    <b>123456789:AAG90e14-0f8-40183D-18491dDE</b>

    For a description of the Bot API, see this page:
https://core.telegram.org/bots/api

7. Note down the 'token' mentioned above.

8. Type `/setprivacy` to @botfather.

   ![botfather later conversation](http://i.imgur.com/tWDVvh4.png)

9. @botfather replies with `Choose a bot to change group messages settings.`

10. Type `@BotName_bot` (change to the username you set at step 5
above, but start it with `@`)

11. @botfather replies with

    'Enable' - your bot will only receive messages that either start
with the '/' symbol or mention the bot by username.
    'Disable' - your bot will receive all messages that people send to groups.
    Current status is: ENABLED

12. Type `Disable` to let your bot receive all messages sent to a
group. This step is up to you actually.

13. @botfather replies with `Success! The new status is: DISABLED. /help`


|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

## Receive data
You can read incoming data using the following variables:

* ```$MESSAGE```: Incoming messages.
 * ```$MESSAGE[ID]```: Get message ID from the message
* ```$CAPTION```: Captions.
*  ```$BOT```: This array contains the name, username and user of the bot.
 * ```${BOT[NAME]}```: Bot name
 * ```${BOT[USER]}```: Bot user
 * ```${BOT[ID]}```: Bot ID
*  ```$CHAT```: This array contains the chat ID and chat title.
 * ```${CHAT[ID]}```: Chat ID
 * ```${CHAT[TITLE]}```: Chat title
 * ```${CHAT[TYPE]}```: Chat type
* ```$USER```: This array contains the first name, lastname, username and user id of the current user.
 * ```${USER[ID]}```: User id
 * ```${USER[FIRST_NAME]}```: User's first name
 * ```${USER[LAST_NAME]}```: User's last name
 * ```${USER[USERNAME]}```: Username
*  ```$REPLY```: This array contains information about reply.
 * ```$reply```: Indicate if the message send by the bot will be reply or not
 * ```${REPLY[ID]}```: Get ID by reply
 * ```${REPLY[FIRST_NAME]}```: Get first name by reply
 * ```${REPLY[LAST_NAME]}```: Get last name by reply
 * ```${REPLY[USERNAME]}```: Get username by reply
*  ```$MEMBERS```: This array contains information about the members.
 *  ```${MEMBERS[COUNT]}```: Get the number of members in the chat
* ```$iUSER```: This array contains the information of the user in inline queries.
 * ```${iUSER[FIRST_NAME]}```: Get first name
 * ```${iUSER[LAST_NAME]}```: Get last name
 * ```${iUSER[USERNAME]}```: Get username
* ```$iQUERY```: This array contains information of inline queries.
 * ```${iQUERY[ID]}```: Contains ID
 * ```${iQUERY[MSG]}```: Contains msg
* ```$NEW_MEMBER```: This array contains the information of new members joined/added.
 * ```${NEW_MEMBER[ID]}```: Get ID
 * ```${NEW_MEMBER[FIRST_NAME]}```: Get first name
 * ```${NEW_MEMBER[LAST_NAME]}```: Get last name
 * ```${NEW_MEMBER[USERNAME]}```: Get username
* ```$OUT_MEMBER```: This array contains the information of members kicked/autokicked
 * ```${OUT_MEMBER[ID]}```: Get ID
 * ```${OUT_MEMBER[FIRST_NAME]}```: Get first name
 * ```${OUT_MEMBER[LAST_NAME]}```: Get last name
 * ```${OUT_MEMBER[USERNAME]}```: Get username
* ```$URLS```: This array contains documents, audio files, stickers, voice recordings and stickers stored in the form of URLs.
 * ```${URLS[AUDIO]}```: Audio files
 * ```${URLS[VIDEO]}```: Videos
 * ```${URLS[PHOTO]}```: Photos (maximum quality)
 * ```${URLS[VOICE]}```: Voice recordings
 * ```${URLS[STICKER]}```: Stickers
 * ```${URLS[DOCUMENT]}```: Any other file
* ```$CONTACT```: This array contains info about contacts sent in a chat.
 * ```${CONTACT[NUMBER]}```: Phone number
 * ```${CONTACT[FIRST_NAME]}```: First name
 * ```${CONTACT[LAST_NAME]}```: Last name
 * ```${CONTACT[ID]}```: User id
* ```$LOCATION```: This array contains info about locations sent in a chat.
 * ```${LOCATION[LONGITUDE]}```: Longitude
 * ```${LOCATION[LATITUDE]}```: Latitude

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

## Usage
### Messages
To send messages use the ```send_message``` function:
```
send_message "${CHAT[ID]}" "lol"
```
To send markdown put the following strings before the text, depending on the parsing mode you want to enable:
```
send_markdown_message "${CHAT[ID]}" "*This is a text in bold in markdown*"
```
```
send_markdown_message "${CHAT[ID]}" "_This is a text in italic in markdown_"
```
- More information about markdown messages [here](https://core.telegram.org/bots/api#markdown-style)

HTML Format:
```
send_html_message "${CHAT[ID]}" "<b>This is a text in bold in html</b>"
```
```
send_html_message "${CHAT[ID]}" "<i>This is a text in italic in html</i>"
```
- More information about html messages [here](https://core.telegram.org/bots/api#html-style)

Also, you can indicate if the message It's a reply
``` bash
# It's a example, you can use reply with send message or markdown and html
send_markdown_message "${CHAT[ID]}" "*Replying*" "$reply"
```

Sending message without notifications or sounds:
``` bash
# Compatible with markdown
send_silently_message "${CHAT[ID]}" "You can't receive this message with notification..."
```

This function also allows a third parameter that disables additional function parsing (for safety use this when reprinting user input):
```
send_message "${CHAT[ID]}" "text" "safe"
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Files
To send files like photos, videos, etc. You will need use:
```
send_file "${CHAT[ID]}" "./doge.jpg" "Description"
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Locations and venues
To send locations use the ```send_location``` function:
```
send_location "${CHAT[ID]}" "Latitude" "Longitude"
```
To send venues use the ```send_venue``` function:
```
send_venue "${CHAT[ID]}" "Latitude" "Longitude" "Title" "Address" "optional foursquare id"
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Forwards
To forward messages use the ```forward``` function:
```
forward "${CHAT[ID]}" "from_chat_id" "message_id"
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Actions
To send a chat action use the ```send_action``` function.
Allowed values: typing for text messages, upload_photo for photos, record_video or upload_video for videos, record_audio or upload_audio for audio files, upload_document for general files, find_location for locations.
```
send_action "${CHAT[ID]}" "action"
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------


### Keyboards
You can send a keyboard with multiples forms.
To send custom keyboards use the ```send_keyboard``` function:
```
send_keyboard "${CHAT[ID]}" "Text that will appear in chat?" "Yes" "No"
```
To create interactive chats with keyboards, locations ,etc. Write (or edit the question script) a normal bash (or C or python) script, chmod +x it and then change the argument of the startproc function to match the command you usually use to start the script.
The text that the script will output will be sent in real time to the user, and all user input will be sent to the script (as long as it's running or until the user kills it with /cancel).
To open up a keyboard in an interactive script, print out the keyboard layout in the following way:
```
echo "Text that will appear in chat? mykeyboardstartshere \"Yes, sure\" \"No, highly unlikely\""
```
Same goes for files:
```
echo "Text that will appear in chat? myfilelocationstartshere /home/user/doge.jpg"
```
And locations:
```
echo "Text that will appear in chat. mylatstartshere 45 mylongstartshere 45"
```
And venues:
```
echo "Text that will appear in chat. mylatstartshere 45 mylongstartshere 45 mytitlestartshere my home myaddressstartshere Diagon Alley N. 37"
```
You can combine them:
```
echo "Text that will appear in chat? mykeyboardstartshere \"Yep, sure\" \"No, highly unlikely\" myfilelocationstartshere /home/user/doge.jpg mylatstartshere 45 mylongstartshere 45"
```
Please note that you can either send a location or a venue, not both. To send a venue add the mytitlestartshere and the myaddressstartshere keywords.

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Inline queries
The following commands allows users to interact with your bot via *inline queries*.
In order to enable **inline mode**, send `/setinline` command to [@BotFather](https://telegram.me/botfather) and provide the placeholder text that the user will see in the input field after typing your bot’s name.

Note that you can't modify the first two parameters of the function `answer_inline_query`, only the ones after them.

To send messsages or links through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "article" "Title of the result" "Content of the message to be sent"
```
To send photos in jpeg format and less than 5MB, from a website through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "photo" "A valid URL of the photo" "URL of the thumbnail"
```
To send standard gifs from a website (less than 1MB) through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "gif" "gif url"
```
To send mpeg4 gifs from a website (less than 1MB) through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "mpeg4_gif" "mpeg4 gif url"
```
To send videos from a website through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "video" "valid video url" "Select one mime type: text/html or video/mp4" "URL of the thumbnail" "Title for the result"
```
To send photos stored in Telegram servers through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "cached_photo" "identifier for the photo"
```
To send gifs stored in Telegram servers through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "cached_gif" "identifier for the gif"
```
To send mpeg4 gifs stored in Telegram servers through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "cached_mpeg4_gif" "identifier for the gif"
```
To send stickers through an *inline query*:
```
answer_inline_query "$iQUERY[ID]" "cached_sticker" "identifier for the sticker"
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Inline keyboards
Now, you can add your own inline keyboards.

You need edit the file inline_keyboards.sh and add your own keyboard (inline)
The file inline_keyboards.sh you'll find it in _settings/_

Just a keyboard ([example 1](https://github.com/iicc1/TgBash/blob/master/settings/inline_keyboards.sh#L10-L12))
```bash
# The field inline_keyboard is required, set NAME and then the symbol '='.
inline_keyboard[NAME]
# And then:
'{"inline_keyboard":[
			[{"text":"Google","url":"'https://google.com'"}]
			]}'
# Look example 1
```
Also, you can add multiples keyboards ([example 2](https://github.com/iicc1/TgBash/blob/master/settings/inline_keyboards.sh#L14-L17), [example 3](https://github.com/iicc1/TgBash/blob/master/settings/inline_keyboards.sh#L19-L22))
```bash
# Keyboard multiple (first keyboard UP and then DOWN)
'{"inline_keyboard":[
 			[{"text":"UP","url":"'https://google.com'"}],
 			[{"text":"DOWN","url":"'https://google.com'"}]
 			]}'
# Look example 2

# Keyboard multiple first keyboard LEFT and then RIGHT)

'{"inline_keyboard":[
			[{"text":"LEFT","url":"'https://google.com'"},
			{"text":"RIGHT","url":"'https://google.com'"}]
			]}'
# Look example 3
```

You need add your keyboard in `commands.sh`
```bash
'/command')
			send_inline_keyboard "${CHAT[ID]}" "Message before" "${inline_keyboard[NAME]}"
			;;
```

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

### Entries
You can add entries taking the text command after the command

*Adding a command*
```bash
echo $MESSAGE | grep -w "/command" #Change "/command" with your command
if [ $? == 0 ]; then
		#action
fi
```

Entries [types]
* ```${ENTRY[1]}```: --- '*```/command this will read the first word```*'

**Result**: *this*

* ```${ENTRY[1-]}```: --- '*```/command this will read all the text```*'

**Result**: *this will read all the text*

* ```${ENTRY[2]}```: --- '*```/command this will read the second word```*'

**Result**: *will*

* ```${ENTRY[2-]}```: --- '*```/command this will read the second word and the next text```*'

**Result**: *will read the second word and the next text*

* ```${ENTRY[3]}```: --- '*```/command this will read the third word```*'

**Result**: *read*


* ```${ENTRY[3-]}```: --- '*```/command this will read the third word and the next text```*'

**Result**: *read the third word and the next text*

And, following the sequence to [5-] (max number)

Examples:

```bash
echo $MESSAGE | grep -w "/test"
if [ $? == 0 ]; then
		send_message "${CHAT[ID]}" "First word: ${ENTRY[1]}
Second word: ${ENTRY[2]}
Third word: ${ENTRY[3]}
Four word: ${ENTRY[4]}
Five word: ${ENTRY[5]}
Text: ${ENTRY[1-]}"
fi
```

Usage: ```/test one two three four five```

Returns: 
```
         First word: one
         Second word: two
         Third word: three
         Four word: four
         Five word: five
         Text: one two three four five
```
        



### Available commands
Commands availables in TgBash Bots

`PV = Private    CH = Chat`

###### Users
| Commmand | Availability | Action |
| :---         |     :---:      |          ---: |
| `/start | /help`  | _PV_     | Send the principal information about the bot.   
| `/info`     | _PV_ / _CH_       | Get information about the bot code with inline keyboard.     
| `/calculator` | _PV_ / _CH_  | Start a interactive calculator.
| `/cancel` | _PV_ / _CH_  | Cancel any currently running interactive chats.
| `/echo <text>` | _PV_ / _CH_  | The bot will send a echo message (markdown compatible).
| `/myinfo ` | _PV_ / _CH_  | The bot will send your info user.
| `/getmembers` | _CH_  | The bot will you send the count of members in the chat.
| `/calc <expr>` | _PV_ / _CH_  | The bot will calculate the expression.
| `/kickme` | _CH_  | You will be autokicked from the chat.
| `/ct <message>` | _PV_ / _CH_  | Send a message to the bot admins.
  
###### Admins
| Commmand | Availability | Action |
| :---         |     :---:      |          ---: |
| `/setlang EN | ES` | _PV_ / _CH_  | Change the lang if is available.
| `/leavechat` | _CH_  | The bot will leave the group with this command.
| `/broadcast <text>` | _PV_ / _CH_  | The bot will send a broadcast (markdown compatible).
| `/kick <by reply>` | _CH_  | The bot will kick the user by reply (the user can back again).
| `/ban <by reply>` | _CH_  | The bot will ban the user by reply (the user cant back again).
| `/unban <by reply>` | _CH_  | The bot will unban the user by reply if is banned.
| `/infobot` | _PV_ / _CH_  | The bot will reply the information of the bot.
| `/su <command>` | _PV_ / _CH_  | Run a command in the console sending the reply.
| `/ip` | _PV_ / _CH_  | The bot will send the IP Server.
| `/gban <by reply>` | _PV_ / _CH_   | The user replied will be gbanned.
| `/ungban <by reply>` | _PV_ / _CH_  | The user replied will be ungbanned

|[return to index](https://github.com/iicc1/TgBash/wiki#index)   |
------------------------------------------------------------------

###  Uses of bot.sh
``` bash
# Starting the bot without tmux
./bot.sh

# Starting the bot with tmux (always running)
./bot.sh tmux

# Attach tmux session
./bot.sh attach

# Kill tmux session
./bot.sh kill

# Send available arguments
./bot.sh args

# Change from pwrtelegram api to telegram api or vice versa.
./bot.sh api

# Get help
./bot.sh help

# Users count
./bot.sh count

# Sending broadcasts to all users
./bot.sh broadcast "Hey everybody! This is a *broadcast*."
```


![banner](https://k44.kn3.net/taringa/2/0/2/6/7/0/05/garifo/63E.jpg)