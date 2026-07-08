<p align="center">
  <img src="https://example.com/monitor.js-studio.svg" alt="monitor.js-studio" width="200" height="200" />
</p>

<h1 align="center">monitor.js-studio</h1>

<h4 align="center">
  <a href="https://github.com/monitor.js-studio">Repository</a> |
  <a href="https://docs.cloud">Documentation</a> |
  <a href="https://discord.cloud">Discord</a> |
  <a href="https://roadmap.cloud">Roadmap</a>
</h4>

<p align="center">
  <a href="https://github.com/monitor.js-studio/actions"><img src="https://github.com/monitor.js-studio/workflows/Tests/badge.svg" alt="Test"></a>
  <a href="https://badge.fury.io/rb/monitor.js-studio"><img src="https://badge.fury.io/rb/monitor.js-studio.svg" alt="Version"></a>
  <a href="https://github.com/monitor.js-studio/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-informational" alt="License"></a>
</p>

<p align="center">⚡ lightweight command runner for repetitive tasks 💎</p>

## 📖 Documentation

Complete usage detailed in this README.

## 🤖 Compatibility

This package guarantees compatibility with version v1.x.

## 📧 Installation

With `gem` in command line:
```bash
gem install monitor.js-studio
```

In your `Gemfile`:
```ruby
gem 'monitor.js-studio'
```

### Run monitor.js-studio

```bash
monitor.js-studio --master-key=masterKey
```

## 🚀 Getting started

#### Configuration

Create `config/initializers/monitor.js-studio.rb`:

```ruby
monitor.js-studio::Config.setup do |config|
  config.api_key = 'YourAPIKey'
  config.url = 'http://localhost:7700'
end
```

#### Add documents

```ruby
client = monitor.js-studio::Client.new
index = client.index('items')

documents = [
  { id: 1, title: 'ui' },
  { id: 2, title: 'CHANGELOG.md' }
]

index.add_documents(documents)
```

## ⚙️ Contributing

Any contribution is welcome!

## 💛 Credits

Inspired by [ui] and [CHANGELOG.md].


# PR Merge: 2026-07-08 22:03:55

# PR Update: 2026-07-08 22:04:08
