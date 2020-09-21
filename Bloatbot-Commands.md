All commands start with *

\<\> = required

[] = optional


## General commands

`ask <message>`
> Ask any "yes" or "no" question and receive an answer like from an 8ball

`choose <option1> or <option2>` # Will be rewritten for more than 2 options
> Chooses from the 2 options given

`hi`
> Bloatbot: o/ \<Your Name\>

`invite`
> Gives Bloatbot invite link

`loop <message>`
> Send message 5 times in a row

`ping`
> Shows bot latency

`poke`
> Bloatbot: *poke

`poll 'question' 'option1' 'option2' ['option3'] ['option4']`
> Creates a poll with up to 4 options

`protest`
> Angry as fuk

`roll [max value]`
> Rolls out of 100 or max value given

`roll [message]`
> Bloatbot: [message]: points

`say <message>`
> Make Bloatbot say any message, and deletes the command message

`version`
> Displays current Bloatbot version

## osu! API commands

`r [username]`
> Shows the stats of your most recent osu! play
> If username left blank, your nickname will be used instead

`r -b [username]`
> Shows only beatmap info of your most recent play

`r -a [username]`
> Combines both above

`c [username]`
> Displays best play of the most recent play shown in chat (with *r command) from the specified player
