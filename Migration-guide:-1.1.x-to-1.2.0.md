### Migrating projects from 1.1.x to 1.2.0 

All previous code should work as-is due to protections and a compatibility script, but please make the following changes to your code to avoid future issues:
- If you are using the `scriptScope` argument in `timer_set_script`, please add `fuwaevent.onComplete` as the argument immediately before it
   - Before: `timer_set_script(myTimer,myScript,[myArgument],myInstance);`
   - After:`timer_set_script(myTimer,myScript,[myArgument],fuwaevent.onComplete,myInstance);`
- Replace`timer_unpause` with `timer_resume`
- Replace`timer_create_paused` with `timer_create_stopped`