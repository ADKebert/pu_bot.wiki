# Initial Project Setup

## Install Elixir

First you'll need elixir working on your machine. Recommend installing via version manager asdf:

[asdf](https://asdf-vm.com/guide/getting-started.html)

You'll need to add the Erlang plugin first

`asdf plugin add erlang https://github.com/asdf-vm/asdf-erlang.git`

and then install a [compatible erlang version](https://hexdocs.pm/elixir/master/compatibility-and-deprecations.html#compatibility-between-elixir-and-erlang-otp)  Most likely you can use the latest version, but if not you can replace `latest` with a specific version number

`asdf install erlang latest`

Here's the link to the [full erlang plugin github](https://github.com/asdf-vm/asdf-erlang) in case you run into trouble

Now you'll add the Elixir plugin and then install the latest Elixir version

`asdf plugin-add elixir https://github.com/asdf-vm/asdf-elixir.git`

`asdf install elixir latest`

And here's a link to the [elixir plugin page](https://github.com/asdf-vm/asdf-elixir) just in case.

## Setting the Project Up
Clone the repo where you'd like it on your machine. Recommend Github Desktop for managing your repos and commits but CLI can also work fine.

Navigate to the repo and set your [local versions](https://asdf-vm.com/guide/getting-started.html#local) for Erlang and Elixir

You can verify that with `elixir -v`

Now run `mix deps.get` to install project dependencies.  If this is your first elixir project it will likely prompt about stuff like Hex and Rebar and go ahead and install that too.

Almost ready to run the project, but you'll need to add a few secrets to your environment:

`export PUBOT_GUILD_ID=#####`

`export PUBOT_TOKEN=#####`

or add to your .zshrc (or equivalent if using a different shell) file to persist between terminal sessions

## Try It Out!
Start up an iex session with the project loaded
`iex -S mix`

Start the bot with the supervisor
`PuBot.Discord.Supervisor.init ''`

Now you should be able to use our slash commands in the discord
`/hello`

to exit the iex session you'll press `control + c` twice
