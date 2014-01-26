
The steward's taxonomy consists of a hierarchical system for device prototypes along with a flat namespace for properties.
Although the naming for device prototypes is hierarchical, based on primary function, a given property may appear in any device prototype in which "it makes sense".

Properties are expressed in a consistent set of units:

* _percentage_    - [0 .. 100]
* _degrees_       - [0 .. 360)
* _mireds_        - [154 .. 500] (MK^-1, reciprocal mega-kelvins)
* _meters/second_ - [0 .. N]
* _coordinates_   - [latitude, longitude] -or- [latitude, longitude, elevation] -or- [latitude, longitude, elevation, accuracy]
* _meters_        - [0 .. N]
* _kilometers_    - [0 .. N]
* _milliseconds_  - [0 .. N]
* _id_            - [1 .. N]
* _u8_            - [0 .. 255]
* _s8_            - [-127 .. 128]
* _fraction_      - [0 .. 1]
* _timestamp_     - 2013-03-28T15:52:49.680Z
* _celsius_
* _ppm_
* _decibels_
* _millibars_
* _sigmas_

or as an entry from a fixed set of keywords.

At a minimum,
three properties must be present in all devices:

* _name_ - a string

* _status_ - a keyword:

    * _waiting_ - indicates that the steward is waiting for the device to communicate

    * _busy_ - indicates that the device is busy "doing something"

    * _ready_ - indicates that all is well between the steward and the device

    * _error_ - indicates something else

    * _reset_ - indicates that the device, sadly, requires intervention

    * _on_ or _off_ - for lighting and switches

    * _motion_ or _quiet_ - for motion sensors

    * _idle_, _playing_, or _paused_ - for media players

    * _present_, _absent_, or _recent_ - for presence and sensors

    * _green_, _blue_, _orange_, or _red_ - for reporting steward health

* _updated_ - a _timestamp_

In addition, there are a few optional properties that might be supported by any device:

* _location_ - a _coordinates_ array

* _placement_ - a string (e.g., "front yard")

* _batteryLevel_ - a _percentage_

* _lqi_ - an _s8_ value indicating proximity (higher is closer)

* _nextSample_ - a timestamp

* _text_ - a string

#### Measurement Properties

Certain properties are termed _measurement properties_ in that model a physical characteristic that:

* is measured in a particular set of units (e.g., 'celsius');

* that may be related to the [SI](http://en.wikipedia.org/wiki/International_System_of_Units) system; and,

* and often expressed using a symbol (e.g., 'C').

If you wish for a measurement property to be automatically archived,
then examine the file

    steward/devices/device-sensor.js

to see which measurement properties are currently defined in the _measures_ object, e.g.,

    var measures = { temperature: { symbol: 'C', units: 'celsius', type: 'derivedSI' }
                     ...
                   };

Add to this object as appropriate.
The valid values for the _type_ field are:

* _baseSI_ - one of the seven [SI base units](http://en.wikipedia.org/wiki/SI_base_unit);

* _derivedSI_ - formed by the juxtaposition of [two or more base units](http://en.wikipedia.org/wiki/SI_derived_unit);

* _derivedUnits_ - a unit derived not derived from the SI, but [frequently used in conjunction with the SI](http://en.wikipedia.org/wiki/Non-SI_units_mentioned_in_the_SI); and,

* _contextDependentUnits_ - anything else.


Now let's look at the ten categories of devices.

### Climate
These are devices that monitor or control the "breathable environment".
The naming pattern is:

    /device/climate/XYZ/QUALITY

depending on whether control functions are available.

At a minimum, two properties must be present:

* _lastSample_ - a timestamp

* _temperature_ - in degrees centigrade (celsius)

In addition, depending on the capabilities of the device, additional properties may be present:

* _humidity_ - a percentage

* _co2_ - in parts-per-million

* _noise_ - in decibels

* _pressure_ - in millibars

* _airQuality_ - in sigmas

* _smoke_ - in sigmas

* _co_ - in sigmas

* _no2_ - in sigmas

* _hcho_ - in sigmas

* _needs*_ - _true_ or _false_

* _advise*_ - a string (e.g., "front yard")

Please note that the _updated_ and _lastSample_ properties report different things:
_lastSample_ indicates when the climate properties where last measured,
whilst _updated_ indicates the last change in state for the device
(i.e., it is possible for _updated_ to change regardless of whether _lastSample_ changes;
however, whenever _lastSample_ changes to reflect a more recent measurement,
_updated_ will also change to the current time).

Finally, control devices may have additional properties:

_away_ - either _off_ or _on_

_hvac_ - either _off_, _cool_, _heat_, or _fan_

_fan_ - either _on_, _auto_, or the number of milliseconds that it should run

_goalTemperature_ - the desired temperature

_leaf_ - either _off_ or _on_

### Gateway
These are devices that interface to non-IP devices,
or devices that talk to a cloud-based service to get information about a device in the home.
Accordingly, there are two naming patterns, i.e.,

    /device/gateway/TECHNOLOGY/MODEL
    /device/gateway/TECHNOLOGY/cloud

For example:

    /device/gateway/insteon/hub
    /device/gateway/netatmo/cloud

The _status_ property may be the only property present:

* _status_ - _waiting_, _ready_, _error_, or _reset_

Note that gateways to cloud-based services require authentication information,
which is typically set using either the

    /manage/api/v1/device/create/uuid

or

    /manage/api/v1/device/perform/id

APIs.

### Indicator
These are devices that provide an indication to the user that is related to neither the "lighting environment" or the
"media environment".
The naming pattern is:

    /dev/indicator/XYZ/MEDIA

where MEDIA is usually _text_.

The _status_ property may be the only property present:

* _status_ - _waiting_, _ready_, or _error_

As with gateway devices for cloud-based services,
once initialized,
these devices are almost entirely uninteresting to the user.

### Lighting
These are devices that control the "lighting environment".
The naming pattern is:

    /device/lighting/XYZ/bulb
    /device/lighting/XYZ/cfl
    /device/lighting/XYZ/downlight
    /device/lighting/XYZ/led
    /device/lighting/XYZ/lightstrip
    /device/lighting/XYZ/uplight

Given the range of physical properties,
it is challenging to provide an abstraction which preserves the fidelity of the device-specific color model.

The _status_ property indicates the current state of the bulb:

* _status_ - _waiting_,  _on_, or _off_

At a minimum, two tasks must be available:

* _on_ - turns the light on

* _off_ - turns the light off

Any of these properties may be present, which are set with the _on_ task:

* _color.model_ - defines the model and parameters, any combination of:

    * _color.rgb_ - with parameters _r_, _g_, and _b_, each a integer-value between 0 and 255

    * _color.rgb16_ - with parameters _r_, _g_, and _b_, each a integer-value between 0 and 65535

    * _color.rgbow_ - with parameters _r_, _g_, _b_, _o_, and _w_, each a integer-value between 0 and 255

    * _color.hue_ - with parameters _hue_ (in degrees) and _saturation_ (as a percentage)

    * _color.temperature_ - with parameter _temperature_ expressed in mireds

    * _color.cie1931_ - with parameters _x_ and _y_ expressed as a real-value between 0 and 1

With respect to the color model,
the list above is presented starting at the least-desirable (_rgb_) to the most-desirable (_cie1931_).
Clueful clients that manage the lighting environment should take note of which models are supported by a device and use the
most desirable.

In addition, there are some optional properties:

* _brightness_ - an integer-value percentage of the bulb's possible output

* _color.fixed_ - _true_ or _false_ (if true, the color may not be changed)

* _pps_ - _u16_ the number of pixels in a pixel strip


### Media
These are devices that control the "media environment".
The naming pattern is:

    /device/media/XYZ/audio
    /device/media/XYZ/netcam
    /device/media/XYZ/video

At a minimum, these properties must be present:

* _status_ - one of _idle_, _playing_, _paused_, or _busy_

* _track_ - defines the track information:

    * _title_, _artist_, and _album_ - strings

    * _albumArtURI_ - a URI

* _position_ - an integer-value indicating the number of milliseconds

* _volume_ - an integer-value percentage of the device's possible output

* _muted_ - either _on_ or _off_

At a minimum, these tasks must be available:

* _play_ - plays the _url_ parameter (or resumes playback if the _url_ isn't present)

* _stop_ - stops playback

* _pause_ - pauses playback

* _seek_ - to the _position_ parameter

* _set_ - set any of these parameters: _position_, _volume_, and/or _muted_

### Motive
These are devices that have some movement capability: either rotational or mobile.
The naming pattern is:

    /device/motive/XYZ/2d
    /device/motive/XYZ/3d
    /device/motive/XYZ/ptz
    /device/motive/XYZ/automobile

_under review_

### Presence
These are devices that report presence.
The naming pattern is:

    /device/presence/XYZ/fob
    /device/presence/XYZ/mobile

At a minimum, two properties must be present:

* _status_

    * _present_ - the device is currently detected

    * _absent_ - the device is no longer detected

    * _recent_ - the device was recently detected (to save device power, the steward does not continuously probe the device)

* _lqi_ - an integer-value between -127 and 128 indicating proximity (higher is closer)

At a minimum, one task must be present:

* _alert_ - causes the presence device to emit a visual and/or audio signal

    *  _level_ parameter: one of _none_, _mild_, or _high_

### Sensor
These are devices that measure one physical quality (such as motion).
The naming pattern is:

    /device/sensor/XYZ/QUALITY

At a minimum, one property must be present:

* _lastSample_ - a timestamp

### Switch
These are devices that control power either in binary (_onoff_), contiguously (_dimmer_), or as a group (_strip_).
In addition, this category also includes devices that monitor power (_meter_).
The naming pattern is:

    /device/switch/XYZ/dimmer
    /device/switch/XYZ/meter
    /device/switch/XYZ/onoff
    /device/switch/XYZ/strip

The _status_ property may be the only property present:

* _status_ - _on_, _off_, _busy_, or _waiting_

For devices that control power,
at a minimum,
two tasks must be available:

* _on_ - turns the power on

    * _level_ (_dimmer_ only) - an integer-value percentage of the switch's possible output

* _off_ - turns the power off

### Wearable
These are devices that are similar to fob devices, but meant to be more personal.
The naming pattern is:

    /device/wearable/XYZ/watch

Please consult the section on _Presence_ devices for further details.
(In the future, it is likely that this device prototype will have additional features.)
