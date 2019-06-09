> Q: **What exactly is this library useful for?**
>
> A: Quite a lot of things, actually. It is useful for anything from retrofitting an outreach robot with an Arduino (to avoid having to mess with flakey ZTE Speeds and MR controllers) to building an Arduino-powered hardware testing box.

> Q: **Can I directly use a Java OpMode with this library?**
>
> A: No. First, you need to port your OpMode to C++. Then, you must change your hardware initialization procedure, because this library has no concept of a 'hardwareMap' or 'config files'. However, this library aims to mirror the SDK's motor/servo API as closely as possible, so that code can be ported with minimal modifications outside of Java-->C++ syntax changes.

> Q: **What is the maximum number of HiTechnic controllers I can use with this library?**
>
> A: Up to 4