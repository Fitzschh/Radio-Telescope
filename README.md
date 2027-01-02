# Scientific Instrument: Radio Telescope using SDR Technology

## Construction and Implementation of a Scientific Data Acquisition Instrument; and Experimentation with Radio Astronomy

### Hardware and Software Application through Scientific Experiments

![Radio Telescope](assets/radio-telescope-header-img.png)

## Overview

### What the project aims for

The project aims to successfully assemble a scientific instrument; a radio telescope specifically. And use that instrument as a data acquisition device and perform experiments evaluated through software means. This highlights both hardware and software knowledge and the application of both discipline into one tangible and functional project. Two distinct experiments will be performed through this scientific instrument:

1. Solar Power Spike Detection
2. Tracing Neutral Hydrogen from Milky Way's Hydrogen Line

By performing these experiments, this would mark that the successfully built radio telescope is capable of performing actual radio astronomy projects. 

### Motivation

By committing to this project, it would explore the ability to understand both hardware and software applications. Moreover, since the project aims to perform actual scientific experiments, it would undoubtedly introduce environmental factors that cannot be replicated through simulated experiments like a verified dataset. To be able to create a scientific experiment and perform raw experiments with it would prove scientific competence and would be a solid introduction toward experimental physics.

## Solar Power Spike Detection Experiment

### <ins>Introduction</ins>

Radio waves exists everywhere in a day to day occurrence, our electronic devices emits most of it. Usually, we correlate radio waves mostly with radios, antennas, televisions, and phones. But in reality, radio waves exists naturally; and we were only able to understand its nature that allowed us to manipulate it and utilize such occurrence. And there is one wave that is particularly strong that it out powers the radio waves existing that is surrounding us, that would be the Sun's radio wave. 

The goal of this experiment is to intercept that radio wave and analyze the power spike it creates compared to the common radio waves we receive most of the time. By setting up a radio telescope using an old generic Ku-band LNB (Low Noise Block) for TVs, and an RTL-SDR Blog V4 Lite to convert that frequency into digital data to be used for data analysis and graph observations.


### <ins>Project Initialization</ins>

Building a radio telescope from scratch is inherently difficult. But building it while utilizing available resources would lessen that difficulty significantly. For this project, we will be using the following resources:

| Instrument | Image | Notes |
| --- | --- | --- |
| Dish | <img src="instruments/dish/dish_condition_img6.jpg" alt="Satellite dish" width="300"> | <br> By using an old satellite dish, a fully parabolic dish is acquired and is eliminating the risk of creating one from scratch which could potentially cost too much time due to imperfections regarding its parabolic shape. Moreover, this saves resources and in financial aspects as well since this satellite dish isn't used anymore.<br>|
| SDR Blog | <img src="instruments/components/rtl-sdr-blog-v4l.jpg" alt="SDR Blog" width="300">| <br> To convert the raw radio frequencies the radio telescope receives into digital data that could be interpreted through software. In this case, RTL-SDR Blog V4 Lite is a solid choice in terms of budget and sustainability.<br>|
| Bias Tee | <img src="instruments/components/Bias-Tee.jpeg" alt="Bias Tee" width="300">| <br> In order to power the old Generic Ku-Band LNB used for TV, at least 13V should be passed through to power it. The Bias Tee's role is to only let the 13V of power pass through the coaxial cable connected toward the Generic Ku-Band LNB, while blocking voltage that could damage the computer as well as the SDR-Blog on the other end.<br>|
| AC/DC Adaptor | <img src="instruments/components/ACDC_adaptor.jpeg" alt="AC/DC Adaptor" width="300"> | <br> To provide the exact amount of voltage for the old Generic Ku-Band LNB, an AC/DC Adaptor transforms AC supply into a 13V DC power supply which will be used to power the LNB through Bias Tee then toward the coaxial cable connecting the LNB. <br>|
| Mini-PC | <img src="instruments/hardware/pc_used_exp.jpg" alt="Mini PC" width="300">| <br> Since long radio observations is essential, a PC capable of running on long duration is a non-negotiable. As such, we will be using an old Mini-PC with an outdated chip as it is capable enough for the purpose of the experiment. Normally, it would be bearable to run the PC with a Windows as its operating system. So instead, Linux Debian was used as the operating system of the PC to reduce RAM usage and expend them for scientific workflows.<br>|
| Generic Ku-Band LNB |<img src="instruments/components/old_ku_band_lnb.jpeg" alt="Generic LNB" width="300">| <br> To successfully detect and record radio waves, a receiver must exist along with the dish, since the experiment aims to detect the solar power spike when faced directly on the sun; an old Generic Ku-band LNB should be enough to trace this particular phenomenon. <br>|


### <ins>Physics Fundamentals</ins>

#### <ins>Waves</ins>

A wave is a disturbance that propagates through space or a medium, transferring energy from one location to another. What exactly does "propagates" mean? Consider a bunch of people lining up in a straight line, suppose they are playing a game. A game where the first person starts by tapping the person in front of them. The rules is simple, when a person is tapped, they have to tap the ones in front of them. And once they have tapped someone, their hands must go down. 

Now suppose a tap started from the first person on the line. Let's say that person is called Person $A$. In front of Person $A$, stands Person $B$; $A$ tapped $B$. And after $A$ successfully tapped $B$, $A$ put his arms down. Now $B$ has to tap the person in front of them. Now suppose the one standing in front of $B$ is $C$, and in front of $C$ is $D$, and so on. 

We should be getting this:

$$
A \rightarrow B \rightarrow C \rightarrow D \rightarrow E \rightarrow \cdots
$$

Now we should be seeing a phenomenon where a tap is being passed from one person to another continuously until the end is reached. We can also see this same phenomenon when we drop an object on a water, and it ripples starting from the source of the drop. The tap in our example is what serves as **energy** being transferred from one point to another, and the people lining up, serves as a **medium** where the energy must travel. 

Notice that the tap traveled starting from the first person to the last, without the first person moving away from its original position. This is what a wave basically looks like conceptually. 

So in definition:

$$
\text{Waves transport energy without necessarily transporting matter over the same distance.}
$$

We know that the ripples occurred when an object causes a disturbance on the water, which is an example of a wave.

But these are not the kind of waves we will be tackling down with our project. What exactly are the difference?

There are two types of waves:

1. **Mechanical Waves**

Mechanical waves require a physical medium to propagate.

That's where the example of water waves traveling across the surface of water is categorized into.

Even sound is also one of the waves that falls under the mechanical waves category, since when we remove air, which is the medium for sound, ordinary sound cannot propagate and such no sounds travels through a vacuum. 

2. **Electromagnetic Waves**

Electromagnetic waves are different. They do not require a physical medium.

They can propagate through a vacuum, which is precisely how sunlight travels from the Sun to Earth.

There are two changing fields in an electromagnetic wave:
- An electric field
- A magnetic field

These fields oscillate perpendicular to one another and to the direction in which the wave propagates. 

Visible light, infrared radiation, ultraviolet radiation, X-rays, and radio waves are all forms of electromagnetic radiation.

The Sun does not only emit visible light. It also emits electromagnetic radiation at radio frequencies.

#### <ins>Radio Waves</ins>

Radio waves are a type of electromagnetic radiation. They are produced by various natural and artificial sources, including stars, planets, communication equipment, and the Sun.

Radio waves have three important properties:
- **Frequency**: How many wave cycles occur per second, measured in Hertz (Hz).
- **Wavelength**: The distance covered by one complete wave cycle.
- **Amplitude**: The strength of the oscillating electromagnetic field.

Frequency and wavelength are related by the speed of light:

$$
c = f \lambda
$$

Where:
- $c =$ Speed of light
- $f =$ Frequency
- $\lambda =$ Wavelength

Unlike visible light, radio waves cannot be directly observed by the human eye. Specialized equipment is required to receive and measure them.

#### <ins>The Sun</ins>

The Sun, residing at the center of our solar system. It provides light and energy, which is essential for our biological necessities, especially with plants and humans itself. It is a natural source of electromagnetic radiation, emitting energy across a wide range of frequencies, including radio waves. 

While most people are familiar with observing the Sun through visible light, it can also be studied through its radio emissions. 

Observing the Sun through radio frequencies provides another way of studying its activity beyond what can be seen through ordinary optical observation. 
