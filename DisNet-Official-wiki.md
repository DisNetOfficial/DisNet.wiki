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

## await DisNet.messagesManager.sendData(server_id, message): Sends a message to the specified channel.

chanell: Channel ID.

message: Message to send.

## data = await DisNet.messagesManager.getData(server_id, messagesLength=None, messagesNum=None): Retrieves messages from the specified channel.

chanell: Channel ID.

messagesLength: Number of messages to retrieve (default is None).

messagesNum: Message number to retrieve (default is None).

## await DisNet.messagesManager.clearMessages(server_id, messagesLength=None, messagesNum=None): Deletes messages from the specified channel.

chanell: Channel ID.

messagesLength: Number of messages to delete (default is None).

messagesNum: Message number to delete (default is None).

## await DisNet.messagesManager.editMessages(server_id, messagesLength=None, messagesNum=None, newMessage='pon'): Edits a message in the specified channel.

chanell: Channel ID.

messagesLength: Number of messages to edit (default is None).

messagesNum: Message number to edit (default is None).

newMessage: New text for the message.

## await DisNet.DBase(сhanell).addData(kwargs): Adds data to the database. Data is passed as key-value pairs.

chanell: Chanell ID.

kwargs: Parameters to add to the database.

## findIs, data = await DisNet.DBase(chanell).findInDBase(need): Searches for data in the database that matches the provided set of values.

fineIs: True/False depending on whether the data with this value was found.

data: The found data.

chanell: Chanell ID.

need: Dictionary with keys and values for search.

## await DisNet.DBase(chanell).editDBasaData(oldData, newData): Edits data in the database, replacing old data with new data.

chanell: Chanell ID.

oldData: Old data to search for.

newData: New data to replace the old one.