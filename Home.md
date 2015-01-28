Welcome to the infoub wiki!

Here, I would like to present a proposal for a generalized Uribeacon endpoint specification.

To be able to test this, I registered (among others) infoub.com and infoub.net.

# Rationale

There is not much space for the URL in a Uribeacon advertisement. There are also no 1,2 or 3 letter domains
left... But since the Uribeacon specification shortens several well-known TLD extensions everywhere in the URL
we can make use of that particular feature: '.infoub' in Uribeacon space resolves to three bytes, leaving
14 bytes for more information! This is enough to provide information about the (approximate) location of the beacon and more, like sensor data.


# Location information

Location information is provided in the Uribeacon URL as the first path in the hostname.
It can be any valid string that resolves to a geohash. Any length is allowed, but the longer the
length the better the location resolution will become. This also means that more precise location specifications leave less room for sensor information. It's more or less like Heisenbergs uncertaincy principle: the better we define one piece of information, the less precise the other becomes (and vice versa).

If the string does not decode to a valid geohash, it is used as a (possibly) unique identifier for that
beacon.

# Sensor information

Since we stashed the location information in the beginning of the hostname, we are left with the
path part to specify sensor information. So what types of sensor data do we want to be able to report ?

- temperature
- pressure
- light
- humidity
- a simple count
- ...

For each sensor type we can reserve a letter, [a-zA-Z0-9] leaves us with 62 sensor types already. If we need more, we'll have to resort to 2 character codes, stripping an extra character away from the location precision.

For now, I've only implemented temperature measurements ('t'). Assumed to be in deg. C since this unit contains the least amount of characters in our normally used range (w.r.t K and deg. F).

So, [http://u1hr8.infoub.net/t34.5667](http://u1hr8.infoub.net/t34.5667) will result in a page that
reports that the temperature is 34.5667 deg. C at that location (given in lat, lng).



TBD

