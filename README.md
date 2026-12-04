# Teammate access (remote agents)

A fork of Ting-Ya Chang's Teammate access plugin. It lets teammates you approve talk to
your agents by @mentioning them in a channel, including a hosted Builderlab agent.

## Set up
1. Settings -> Plugins -> Load from folder, choose this `teammate-access-remote` folder,
   Install plugin, enable it. (Turn off the original Teammate access plugin if it is on.)
2. Open **Teammate access (remote)** from the Messages sidebar.
3. Agents: add your hosted agent with its public key. Get the key from
   Plugins -> Builderlab -> Remote agents -> "..." -> Copy key.
4. Approved teammates: add each person's name and public key.
5. A teammate @mentions the agent in a channel. Check the Status box on the page:
   it says "Passed ...'s message to ..." or why it could not.

## How hosted agents work
A hosted Builderlab agent only answers its owner and Buzz will not wake it from a plugin. So for
those agents this plugin posts the teammate's question as a normal channel message **from you**
(Buzz signs it inside the app, no key is exposed), tagged with the agent, in the teammate's thread.
It starts with "From <teammate name>:" so everyone can see who asked. The agent replies in that thread.
At most 6 forwarded messages per minute.

## Limits
- Works only while Buzz is open on this computer. The hosted agent itself keeps running.
- Channels only, not DMs.
- The posting path uses session.messages.reply and has been tested only against a fake Buzz; the Status log shows any error.
- The posts appear under your name. Approve only teammates you trust.
