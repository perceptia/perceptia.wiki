Overview of architecture of `perceptia`
=======================================

Threading - `dharma`
--------------------

For thread management and inter-thread communication `perceptia` uses its home-grown framework - `dharma`. Its aim is to abstract threading in simple and configurable way.

`dharma` introduces term of _module_. _Module_ is piece of code running in one thread (_event loop_). Many _modules_ may share the same thread. Communication between _modules_ is done via _signals_ to which _modules_ can subscribe.

This approach allows to write _modules_ code like in simple one threaded application and ensures modularization and scalability by introducing clear interface between _modules_. It will become more clear in example below. 

`dharma` also allows subscription for device events via `epoll`.

Abstraction - `qualia`
----------------------

`qualia` is crate that provides simple structures common to most other crates and traits allowing make all other crates independent from one another and easily unit testable.

Crates
------

`perceptia` consists of several crates. All of them are presented [here](https://github.com/perceptia/perceptia/blob/master/info/contributing.md#directories). Most high-level are:

* `device_manager` - as name suggests - manages the devices
* `exhibitor` - manages creation of displays and frames
* `wayland_frontend` - provides communication with Wayland applications (other _frontends_ are also possible)
* `aesthetics` - manages appearance of `perceptia` using the same interface as _frontends_ (creating surfaces). E.g. it sets background or default cursor.

These four are provided with _module_ implementation.

Example
-------

Say new output is connected. `device_manager` detects that and notifies other modules about this events. It does not bother whom to inform and when they will handle it - it just sends signal. Signal is received by `wayland_frontend` (it must provide hardware information to clients) and by `exhibitor`. `exhibitor` creates display, populates it with workspace and possibly does other configured stuff, and notifies others about this event. `aesthetics` and `wayland_frontend` are subscribed. `aesthetics` sets background, and `wayland_frontend` informs clients about new output. Again - `exhibitor` doesn't care who and how processes the signal. It may happen right away in other thread or in the same thread after `exhibitor` finishes its job.

Summary
-------

The core `perceptia` is actually one crate - main function configuring which _module_ goes to which _event loop_ and implementation of `dharma` _modules_ for four main crates. In future it will be possible to inject code in predefined places (allowing to write plugins) what will fulfill the picture of modularity.