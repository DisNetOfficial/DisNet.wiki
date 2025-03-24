DisNet

DisNet is a modified version of the discord.py library designed for creating online games or applications. This library does not require a host or other complex setups, making it convenient for quickly creating servers using Discord bots.

Installation

To install DisNet, run the following command:

pip install DisNet

Usage Example

Here’s an example of how to use DisNet to create a simple Discord bot:

import DisNet.DisNet as ds

# Create the bot
bot = ds.bot
# Bot token
TOKEN = 'YOUR_DISCORD_TOKEN'

@bot.event
async def on_ready():
    # Example of working with DisNet methods
    await ds.messagesManager.sendData(1351879148343263352, 'Hello, world!')

bot.run(TOKEN)

Methods

    sendData.sendData(chanell, message)
    Sends a message to the specified channel.

        chanell: Channel ID.

        message: The message to send.

    messagesManager.getData(chanell, messagesLength=None, messagesNum=None)
    Retrieves messages from the specified channel.

        chanell: Channel ID.

        messagesLength: The number of messages to retrieve (default is None).

        messagesNum: The message number to retrieve (default is None).

    messagesManager.clearMessages(chanell, messagesLength=None, messagesNum=None)
    Deletes messages in the specified channel.

        chanell: Channel ID.

        messagesLength: The number of messages to delete (default is None).

        messagesNum: The message number to delete (default is None).

    messagesManager.editMessages(chanell, messagesLength=None, messagesNum=None, newMessage=None)
    Edits a message in the specified channel.

        chanell: Channel ID.

        messagesLength: The number of messages to edit (default is None).

        messagesNum: The message number to edit (default is None).

        newMessage: The new content of the message.

    DBase.addData(kwargs)
    Adds data to the database. Data is passed as key-value pairs.

        kwargs: The parameters to be added to the database.

    DBase.findInDBase(need)
    Searches for data in the database that matches the given set of values.

        need: A dictionary with keys and values to search for.

    DBase.editDBasaData(oldData, newData)
    Edits data in the database, replacing old data with new data.

        oldData: The old data to search for.

        newData: The new data to replace the old one.