The telegram notification handler was designed to minimize time and effort spent reading telegram messages from telegram bots. This project is better explained with an example:

Say your telegram bot notifies you of members that have unsubscribed from one of your services, so you receive a message something like 

"Sandra Smith has unsubscribed from the newsletter"

Except, multiple members do this in a day, so you receive 

"Fred Faker has unsubscribed from the newsletter"
"Andrew Apple has unsubscribed from the newsletter"
"Charlie Chaplin has unsubscribed from the newsletter"
"Greta Granger has unsubscribed from the newsletter"

The key information here is the full name. Although there might be different messages coming through, it would is useful to know the number of occurrences of messages that are similar and to know what is unique about each message. In the above message example, we have "unsubscribed from the newsletter" as the similar text, which means the same action is being performed, but we have it for different members:

Sandra Smith, Fred Faker, Andrew Apple, Charlie Chaplin, Greta Granger

And this is the important information of the messages that are repeated. To highlight the important information of similar messages is the goal of the Telegram Notification Handler. 

In its current setting, any similar messages that are sent within 10 seconds of the first message that they are similar to, will not be sent to you. Once the 10 seconds (line 30 of reader.py) has elapsed, the handler will send you a summary of all the unique text that occurred in all the messages sent. The similarity is set to a level of 70% (line 107 and 169 of reader.py).

To send a message from one bot to another bot, you need to first create a Telegram Channel and have the sending and receiving bot both subscribe to the channel. The receiving bot will then receive the messages through the telegram API as usual, except it will be a "channel_post" message





