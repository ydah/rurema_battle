<div align="center">

# RuremaBattle

<p align="center">
  <a href="https://rubygems.org/gems/rurema_battle"><img src="https://img.shields.io/gem/v/rurema_battle?style=flat-square&amp;label=gem&amp;color=319e8c&amp;logo=rubygems&amp;logoColor=white" alt="RubyGems version"></a>
  <a href="https://rubygems.org/gems/rurema_battle"><img src="https://img.shields.io/gem/dt/rurema_battle?style=flat-square&amp;label=downloads&amp;color=4d69af" alt="Total RubyGems downloads"></a>
  <a href="rurema_battle.gemspec"><img src="https://img.shields.io/badge/Ruby-2.5%2B-cc342d?style=flat-square&amp;logo=ruby&amp;logoColor=white" alt="Ruby &gt;= 2.5"></a>
  <a href="https://github.com/ydah/rurema_battle/actions/workflows/main.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/rurema_battle/main.yml?style=flat-square&amp;branch=main&amp;label=CI" alt="CI status"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-356aa0?style=flat-square" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/ydah/rurema_battle/actions/workflows/codeql.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/rurema_battle/codeql.yml?style=flat-square&amp;branch=main&amp;label=CodeQL" alt="CodeQL status"></a>
  <a href="https://github.com/ydah/rurema_battle/actions/workflows/zizmor.yml"><img src="https://img.shields.io/github/actions/workflow/status/ydah/rurema_battle/zizmor.yml?style=flat-square&amp;branch=main&amp;label=zizmor" alt="zizmor status"></a>
  <a href="https://github.com/ydah/rurema_battle/issues"><img src="https://img.shields.io/github/issues/ydah/rurema_battle?style=flat-square&amp;label=issues" alt="Open issues"></a>
</p>

<p align="center">
  <a href="#contributing">Contributing</a> · <a href="#license">License</a>
</p>

</div>

🎮 A game in which you enter the name of the class and compete for the number of letters on rurima's page.

## How to play

1. Install this gem

```bash
$ gem install rurema_battle
```

2. Start the game

You can start the game by running the following command with Class name.
This command will return the number of letters in the class name on the rurema page.

```bash
$ rurema_battle String
```

3. Compete with your friends

You can compete with your friends by entering the class name and comparing the number of letters on the rurema page.

4. More options

You can specify the version of rurema by specifying the version option. The default is 3.4.

```bash
$ rurema_battle String --version=2.7
```

## Contributing

Bug reports and pull requests are welcome on GitHub at https://github.com/[ydah]/rurema_battle.

## License

The gem is available as open source under the terms of the [MIT License](https://opensource.org/licenses/MIT).
