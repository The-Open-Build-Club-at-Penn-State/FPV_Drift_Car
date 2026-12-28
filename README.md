## ESP-32 Based Mini FPV Drift Car

<p align="center">
  <a href="https://godotengine.org">
    <img src="misc/OpenBuildClubDigitalLogo.png" width="400" alt="Open Build Club Logo">
  </a>
</p>

**Table of Contents:**

1.  [What’s this project and why should I care?](#whats-this-project-and-why-should-i-care)

2.  [This is really cool! How do I get started?](#this-is-really-cool-how-do-i-get-started)

3.  [How was this project made and by who?](#who-even-made-this-how-do-i-contribute)

4.  [Who even made this? How do I contribute?](#who-even-made-this-how-do-i-contribute)

**TLDR:** this is a hobby-grade radio-controlled drift car with a camera
attached so you can see out of it. Typical ones from the market are too
expensive, so we at Penn State’s Open Build Club are creating an
open-source version to outperform the competition for a fraction of the
price **(our car is on a strict \$50 budget!)**.

*[\[Link to skip to “This is really cool! How do I get started?\]](#this-is-really-cool-how-do-i-get-started)*

<img src="readme_images/image1.jpeg" width="290" alt="The car"><img src="readme_images/image2.jpeg" width="315" alt="The car">

“Looks a little rough, but it drives great, I promise.” (This is clearly
a work in progress)

## What’s this project and why should I care?

RC drift cars are some of the coolest things to ever exist, especially
the indoor ones on a rainy day. However, an entry-level 1/16 scale setup
will set you back around 80 bucks, let alone a nice pro-spec that’ll
cost around \$150 – 200.

To fix this barrier to entry for hobby-grade RC drifting, we have
created an open-source, 3D printable 1:16 scale car with the ultimate
goal of matching the performance of a high-end setup while costing only
\$50 to make!

Here’s a breakdown of the current features on our open-source build:

**Key Features:**

1.  Fully 3D printable chassis, gears, wheels, and slick tires! (Tested
    with PLA, weighs less than 100g on high infill)

2.  Rear-Wheel Drive

3.  Double wishbone front suspension with flexible chassis

4.  Interchangeable tires

5.  Steep 85-degree steer angle

6.  Quick motor and drivetrain

<img src="readme_images/image3.jpg" width="481" alt="The car is complete">

*A picture of the raw, assembled chassis before mounting electronics*

<img src="readme_images/image4.jpg" width="482" alt="Check the result">

*Front suspension during assembly*

<img src="readme_images/image5.png" width="492" alt="Hand holding the car">

*Showing off the massive steer angle*

Here’s a deeper dive into the specs, you can read on if you want:

Or… *[\[Link to skip to “This is really cool! How do I get started?\]](#this-is-really-cool-how-do-i-get-started)*

**Chassis features:**

- Mono shock double wishbone suspension at the front

- Maximum steer angle of 85 degrees with Ackermann setup

- Camber at front wheels with special, angled tires to maximize contact

- Rear features flexible, compliant design to allow for suspension-like
  movement and slight chassis flex during drifts

- Adjustable wheelbase, front and rear pieces slide against each other

- Adjustable rear track width

- Bearings at all wheels and rotating surfaces

- All wheels are interchangeable to fit any compound you like

- Drives great on rough pavement/asphalt thanks to the suspension!

**Drivetrain Features:**

- Massive 370-size brushed motor paired with a 7.5:1 gear ratio for
  instant torque and high speeds

- 0.8 mod gears are robust even when 3D printed

- 9g steer servo with metal gears helps keep the costs down

<img src="readme_images/image6.jpg" width="322" alt="Mount a rear wheel"><img src="readme_images/image7.png" width="256" alt="Drivetrain">

*A look at the drivetrain with its gears and motor*

**Electronics Features:**

- An ESP-32 CAM microcontroller is the brain of all operations, send PWM
  signals to the 30A ESC and servo.

- As the name implies, the ESP-32 comes with a camera capable of
  broadcasting FPV footage in real time!

- Car can be controlled via smartphone with HTML code (instructions
  provided), a Bluetooth-capable joystick (like an Xbox controller), or
  by a custom transmitter built from another ESP-32!

<img src="readme_images/image8.jpeg" width="467" alt="Electronics unit">

*Electronics unit soldered onto a perf board*

For an even more in-depth look at the design, check out the “Design
Document” file within the Design Documentation file.

## This is really cool! How do I get started?

1.  Open up the Production Document folder. From there, open the file
    named “Get Started – List of parts” This contains a list of all
    hardware, electronics, and equipment that you must need to build
    this project from start to finish. It also has recommended materials
    and print settings for 3D printing

2.  Go back to the main repo and check out the Production 3D Print
    Files. The files are sorted into varying formats

3.  From the main repo, you can now explore the Production Assembly
    files, which contain the Physical and Electronics assembly guides.

***I recommend at least skimming through these instructions before
starting on the project!***

## Who even made this? How do I contribute?

Contribution information can be found at [CONTRIBUTING.md](CONTRIBUTING.md)

By Open Build Club, a recognized organization of the Pennsylvania
State University in collaboration with Ali Hamdan, check out his
GitHub here: <https://github.com/alihamdanexe>
