# Privacy Policy for the Discord 3D Model GIF Bot

Last updated December 6, 2026

I’m **suchmememanyskill**, the owner and operator of this bot. This policy covers my hosted instance and applies if the bot processes a model you posted, even when someone else asks for the preview. If you use an independently hosted copy, contact its operator about how they handle your data.

## What the bot receives

- **Automatic previews in servers.** When Message Content access is enabled, Discord sends the bot new messages from server channels it can access. These events can include message text, author details, server, channel and message IDs, and attachments. The bot checks attachment filenames for supported extensions. It skips posts from bots and does not need the message text to render a preview.
- **Previews requested from a message.** When you choose **Apps → Preview 3d model** in a server or private conversation, Discord sends the bot the selected message and command details. These include the message author, the person who ran the command, and information needed to reply in that conversation. The selected message can belong to someone else.

## How the bot uses and shares model files

The bot downloads matching STL, 3MF, OBJ, G-code and STEP attachments from Discord and renders them on the machine running the bot. It sends the resulting GIF back to Discord using the model’s original base filename. People who can see the reply can see the preview and its filename.

The bot stores the downloaded model, intermediate image frames and generated GIF in a temporary directory for each attachment. It normally removes that directory when it finishes processing the attachment. An abrupt shutdown can interrupt cleanup. The bot keeps no model library or database of users’ previews.

The source message and the bot’s reply are separate Discord messages. Deleting the source can leave the preview visible. Discord hosts those messages and attachments under its own [Privacy Policy](https://discord.com/privacy).

## What appears in the logs

I use application logs to monitor rendering and diagnose failures. All standard output and standard error from the application are logged, including output from the GIF encoder. For a message with a matching attachment, the bot logs the **original message author’s Discord username and user ID**, the attachment filename and its reported content type. The logs can also contain temporary file paths, rendering progress, timings and error details.

**I rotate the application logs daily. An entry stays in the logs for at most 24 hours.** This limit applies to application logs. Discord messages, posted GIFs and email correspondence have their own retention periods.

## Who receives personal data

Discord receives the bot’s replies. Providers that host the bot or handle support email may process the data needed to provide those services. I may also disclose data when required by law. I do not sell personal data or use model files or Discord activity for advertising or AI training.

If you email me, I use your address and the information you provide to handle your request. I keep that correspondence only as long as needed to resolve it or meet a legal obligation. Where a legal basis is required, I process data to provide the preview service you request, and rely on my legitimate interests in delivering previews in channels where the bot is enabled, diagnosing failures and responding to reports.

## Your choices and requests

You can ask for access to, correction of or deletion of your data, request removal of a bot-posted GIF, or make a privacy complaint. Email [contact@suchmeme.nl](mailto:contact@suchmeme.nl). A Discord message link is the best way to identify a preview. For a log entry, your Discord user ID and the approximate time help me locate it before it expires. You do not need to resend the model.

I may ask for enough information to verify that the request concerns you. I will promptly correct or delete data I control on a verified request unless the law requires me to keep it. For your original upload, you can delete your message in Discord. A moderator with permission can also remove a preview from a server channel.

Depending on where you live, you may also have the right to object to processing, request a restriction or a portable copy of your data, or complain to your local data protection authority. I’ll post revisions to this policy here and update the date above.
