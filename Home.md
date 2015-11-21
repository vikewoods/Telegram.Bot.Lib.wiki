# Welcome to Telegram Bot Library for .NET

The Bot API is an HTTP-based interface created for developers keen on building bots for Telegram. To learn how to create and set up a bot, please read here.

#### Task\<User\> GetMe();
A simple method for testing your bot's auth token.

`Requires` no parameters.

`Returns` basic information about the bot in form of a User object.

`Example` usage:
```csharp
async Task GetMeTest()
{
    var client = new TelegramBot("");
    var getMe = await client.GetMe();

    Console.WriteLine($"[ID:{getMe.Id}] {getMe.FirstName} {getMe.LastName} with username {getMe.Username}");
}
``` 
`Example` response:
```json
{"ok":true,"result":{"id":161652985,"first_name":"visapolandinfo","username":"VisaPolandInfoBot"}}
```

***


#### Task\<List\<Update\>\> GetUpdates(int offset = 0, int limit = 100, int timeout = 0);
Use this method to receive incoming updates using long polling.

`Requires` parameters:

1.  ``offset`` Identifier of the first update to be returned. Must be greater by one than the highest among the identifiers of previously received updates. By default, updates starting with the earliest unconfirmed update are returned. An update is considered confirmed as soon as getUpdates is called with an offset higher than its update_id.
2.  ``limit`` Limits the number of updates to be retrieved. Values between 1 - 100 are accepted. Defaults to 100
3.  ``timeout`` Timeout in seconds for long polling. Defaults to 0, i.e. usual short polling

`Returns` basic information about the bot in form of a User object.

`Example` usage:
```csharp
async Task GetUpdatesTest()
{
    var client = new TelegramBot("");
    var getUpdates = await client.GetUpdates();

    var ar = getUpdates.ToArray();

    foreach (var a in ar)
    {
        Console.WriteLine("Update id is: " + a.UpdateId);
    }
}
``` 
`Example` response:
```json
{"ok":true,"result":[{"update_id":902990197,
"message":{"message_id":81,"from":{"id":101505912,"first_name":"Vik","last_name":"Ewoods","username":"vikewoods"},"chat":{"id":101505912,"first_name":"Vik","last_name":"Ewoods","username":"vikewoods","type":"private"},"date":1448135889,"sticker":{"width":438,"height":512,"thumb":{"file_id":"AAQCABPf1lkqAATYknzl1WgGZ0Z9AAIC","file_size":2800,"width":77,"height":90},"file_id":"BQADAgADOgADyIsGAAFRwAYXeDzUugI","file_size":51308}}}]}
```

***


#### Task\<Message\> SendMessage(int chatId, string text, bool? disableWebPagePreview, int? replyToMessageId, ReplyMarkup replyMarkup);
Use this method to send text messages. On success, the sent Message is returned.

`Requires` parameters:

1.  ``chatId`` Unique identifier for the target chat or username of the target channel (in the format @channelusername). Can be as `int` or a `string`.
2.  ``text`` Text of the message to be sent.
3.  ``disableWebPagePreview`` Disables link previews for links in this message.
4.  ``replyToMessageId`` If the message is a reply, ID of the original message.
5.  ``replyMarkup`` Additional interface options. A JSON-serialized object for a custom reply keyboard, instructions to hide keyboard or to force a reply from the user.

`Returns` The sent Message is returned.

`Example` usage:
```csharp
async Task SendMessageTest()
{
    var client = new TelegramBot("");
    var getMe = await client.GetMe();
    string text = "SendMessageTest";
    var msg = await client.SendMessage(getUpdates[0].Message.Chat.Id, text, false, null, null);
    Console.WriteLine(msg);
}
``` 
`Example` response:
```json
{"ok":true,"result":{"id":161652985,"first_name":"visapolandinfo","username":"VisaPolandInfoBot"}}
```

***

### Next