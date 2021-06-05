## Setup instructions:

0. Import the [latest .yymp file in Releases](https://github.com/kemonologic/fuwafuwa/releases) (Tools -> Import Local Package, click Add All, then Import)
1. Choose a controller (this can be a new one or one of your own, but it must always exist/be persistent!)
2. Add ```fuwa_init()``` to your controller's Create Event
3. Add ```fuwa_cleanup()``` to your controller's Destroy or Clean Up event
4. Add ```fuwa_run()``` to your controller's Begin Step event.
5. _(optional)_ In ```_fuwa_config()```, the following settings are available:
    * ```_FUWA_OPTIONS_FRAMERATE``` will automatically determine your framerate using ```game_get_speed()```, which will be used for all unit conversions. If you'd like to override this, set your game's framerate here.
    * ```_FUWA_OPTIONS_TIMER_CLEAN_INTERVAL``` controls how often (in frames) deactivated timers are scanned and cleaned up
6. Start setting some timers!!!