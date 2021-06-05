## Setup instructions:

0. Import the [latest .yymp file in Releases](https://github.com/kemonologic/fuwafuwa/releases) (Tools -> Import Local Package, click Add All, then Import)
1. Choose a controller (this can be a new one or one of your own, but it must always exist/be persistent!)
2. Add ```fuwa_init()``` to your controller's Create Event
3. Add ```fuwa_cleanup()``` to your controller's Destroy or Clean Up event
4. Add ```fuwa_run()``` to your controller's Begin Step event.
5. _(optional, not necessary for most users)_ Customize [```_fuwa_config()```](https://github.com/kemonologic/fuwafuwa/wiki/_fuwa_config) if desired.
6. Start setting some timers!!!