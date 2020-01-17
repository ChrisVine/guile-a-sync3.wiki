# guile-a-sync3

This is the guile-a-sync3 library.  It provides both an asynchronous
event loop for guile-3.0, and coroutines to enable an event loop
(including other event loops such as the glib event loop) to be used
with 'await' semantics to deal with inversion of control - otherwise
known as "callback hell".  It also makes provision for guile-3.0's
suspendable ports.

The guile-a-sync3 library is provided in seven modules:
* [[(a-sync coroutines)|coroutines]] - provides coroutines for await semantics on asynchronous events
* [[(a-sync event-loop)|event loop]] - provides an event loop for asynchronous events
* [[(a-sync await-ports)|await ports]] - provides procedures for suspendable ports
* [[(a-sync thread-pool)|thread pool]] - provides a thread pool with asychonous procedures
* [[(a-sync monotonic-time)|monotonic time]] - enables monotonic time to be used for timeouts
* [[(a-sync gnome-glib)|gnome glib]] - provides some convenience await procedures for the glib main loop using guile-gnome
* [[(a-sync compose)|compose]] - provides the compose-a-sync macro interface for a-sync coroutines
* [[(a-sync meeting)|meeting]] - provides for synchronization between a-sync or compose-a-sync blocks
* (a-sync g-golf) - provides some convenience await procedures for the glib main loop using g-golf
  * [[(a-sync g-golf base)|g golf base]]
  * [[(a-sync g-golf await-ports)|g golf await ports]]
  * [[(a-sync g-golf meeting)|g golf meeting]]
* (a-sync guile-gi) - provides some convenience await procedures for the glib main loop using guile-gi
  * [[(a-sync guile-gi base)|guile gi base]]
  * [[(a-sync guile-gi await-ports)|guile gi await ports]]
  * [[(a-sync guile-gi meeting)|guile gi meeting]]

For an overview of the operation of this library, see the [[general overview|overview]]
