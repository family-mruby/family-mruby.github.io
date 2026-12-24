# Gems and Web apps

The Modern machines, the Linux program and [Studio](../getting_started/studio.md) can install and use
gems written in plain Ruby for CRuby, and run Web apps written with rack or Sinatra
**(since 3.7.0)**. Retro, StickS3 and AtomS3R cannot.

## Installing a gem

Use a gem's line in the App Store, or `gem` in the [Shell](../getting_started/shell.md):

| Command | What it does |
|---|---|
| `gem search [word]` | The gems that can be installed |
| `gem install <name> [--to sd\|internal]` | Installs a gem and the gems it needs |
| `gem list` | What is installed, and where |
| `gem remove <name> [-f] [--from sd\|internal]` | Removes one. Refused while another gem needs it, unless `-f` is given |

The gems are those in the App Store's lists: rack, Sinatra, mqtt, erb, logger and others. Nothing is
fetched from rubygems.org directly.

Without a place given, a gem goes to the microSD card when one is in (`/mnt/sd/lib/ruby/gems`), else to
the machine's own storage (`/home/lib/ruby/gems`). An app then uses it with `require "rack"`.

## Naming the gems an app uses

An app for the App Store names its gems in the `.app.toml`:

```toml
app_gems = ["sinatra"]
```

When the app is installed, the store asks and then installs the missing ones with it. Gems those need are
found by themselves. Removing the app leaves the gems.

## Threads

`Thread`, `Mutex`, `Queue` and `Monitor` are there. Threads take turns on the app's task, so a gem with a
reader thread, such as mqtt, works as it is. Studio has no threads.

## Web apps

A folder with a `config.ru` and an `.app.toml` is one Web app. Put it in a place such as
`/app/web/<name>/` and the launcher lists it.

```ruby
# config.ru
run lambda { |env|
  [200, { "content-type" => "text/html; charset=utf-8" }, ["<h1>Hello</h1>"]]
}
```

```toml
# hello.app.toml
app_screen_name = "Web: hello"
rack = "config.ru"
rack_port = 8080
default_window_width = 260
default_window_height = 130
single_instance = true
```

| Key | |
|---|---|
| `rack` | The `config.ru` to serve. A folder instead serves the files in it |
| `rack_port` | The port to listen on; 8080 when left out |

Once started, its window shows the URL and the requests. Open the URL in a browser on the same network.
In Studio, press **Open in a tab** to open it in another tab of the same browser. Closing the window stops it.

- Requests are served one at a time. There is no https.
- Anyone on the network can open it; see [Security](../limitations.md#security).
- With only `run`, `use`, `map` and static files, it works without the rack gem.
- In Studio, `Set-Cookie` in an answer does not reach the browser.
- Sinatra calls deeply while loading: put `task_stack_kb = 40` in the `.app.toml`.

Samples are in `/app/web` (hello, `use` and `map`, static files, TODO). The same folder also runs with
`rackup` on a PC.

## Related

- [App settings](../file_formats/app_toml.md)
- [Network](network.md)
