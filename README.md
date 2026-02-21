# Beam
LIDAR autofocus system for various manual and automatic lenses with high-performance dynamic object tracking

## Why?
Traditional autofocus systems have one key problem—they can only tell whether your subject is in focus, not the direction or amount to move to achieve focus. To focus, it just runs a PID control loop: it moves the lens arbitrarily until the image starts to come into focus, then slows down to hit it. This results in "hunting," where the focus target bounces up and down to attempt to find the subject. By contrast (heh), LIDAR systems calibrate the focus ring to a lens, to know exactly where to turn it for a target at each distance. The laser measures the distance to your target, then it can drive the lens as quickly as physically possible to the perfect focus point. 

This is integrated with [eXpandable Motion Platform](https://github.com/justaglitchfl/xmp), to form an interconnected dynamic videography system.
