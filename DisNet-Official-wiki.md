# DisNet

DisNet is a modified version of the discord.py library designed for creating online games or applications. This library does not require a host or other complex setups, making it convenient for quickly creating servers using Discord bots.

Installation

To install DisNet, run the following command:

pip install DisNet

Example Usage

Here’s an example of how to use DisNet to create a simple Discord bot:

import DisNet.DisNet as ds

###  Create the bot
bot = ds.bot
### Bot token
TOKEN = 'YOUR_DISCORD_TOKEN'

@bot.event
async def on_ready():
    # Example usage of methods from DisNet
    await ds.messagesManager.sendData(1351879148343263352, 'Hello, world!')

bot.run(TOKEN)

# Methods

## await sendData.sendData(chanell, message): Sends a message to the specified channel.

chanell: Channel ID.

message: Message to send.

## await messagesManager.getData(chanell, messagesLength=None, messagesNum=None): Retrieves messages from the specified channel.

chanell: Channel ID.

messagesLength: Number of messages to retrieve (default is None).

messagesNum: Message number to retrieve (default is None).

## await messagesManager.clearMessages(chanell, messagesLength=None, messagesNum=None): Deletes messages from the specified channel.

chanell: Channel ID.

messagesLength: Number of messages to delete (default is None).

messagesNum: Message number to delete (default is None).

## await messagesManager.editMessages(chanell, messagesLength=None, messagesNum=None, newMessage=None): Edits a message in the specified channel.

chanell: Channel ID.

messagesLength: Number of messages to edit (default is None).

messagesNum: Message number to edit (default is None).

newMessage: New text for the message.

## await DBase(chanell_id).addData(kwargs): Adds data to the database. Data is passed as key-value pairs.

kwargs: Parameters to add to the database.

## await DBase(chanell_id).findInDBase(need): Searches for data in the database that matches the provided set of values.

need: Dictionary with keys and values for search.

## await DBase(chanell_id).editDBasaData(oldData, newData): Edits data in the database, replacing old data with new data.

oldData: Old data to search for.

newData: New data to replace the old one.