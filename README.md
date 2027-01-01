# Calibrating RGB leds so they output approximately what you expect

The problem I'm trying to solve here is if you take a LED strip such as a ws2812 or sk6812 etc, and you program it to show a specific RGB value, the color it produces is very often very different from how that color code looks on your computer monitor. If you set them to `rgb(255, 255, 255)` they do not produce very clean white. If you set them to orange (`rgb(255, 127, 0)`) they don't really produce orange, and if you set them to anything that looks brown on the computer, the output is definitely not brown.

So can you in software calibrate this and actually have the strips output clean white, orange, brown etc? What we want is basically modifying each RGB value before sending it to the strip, so that the strip actually outputs something close to how the original input RGB is supposed to look.

Turns out there is no clear start-to-finish guide for this on the internets. At least not from what I can find. There are many different guides and videos explaining different topics. There are also guides that intend to explain LED color calibration, but they are hand wavy around the most important steps involved. This guide aims to solve that. It does that by first introducing the required concepts from colorimetry, and then step by step showing how to measure your LEDs and calibrate them.

# Colorimetry theory and vocabulary

### Spectral power distribution

![Spectral power distribution with some standard CIE illuminants](spectral-power-distribution.png)

A spectral power distribution (SPD for short) is a function, $M(\lambda)$, where $\lambda$ is the wavelength of the light in nanometer, and the value of the function is the intensity of the light at that wavelength.

See [Spectrometer](#spectrometer) and [Spectroradiometer](#spectroradiometer) for how to measure these from real light sources.

### Tristimulus values - CIE XYZ

The CIE XYZ color space encompasses all color sensations that are visible to a person with average eyesight. That is why CIE XYZ (Tristimulus values) is a device-invariant representation of color.[5] It serves as a standard reference against which many other color spaces are defined.

Consider two light sources composed of different mixtures of various wavelengths. Such light sources may appear to be the same color; this effect is called "metamerism." Such light sources have the same apparent color to an observer when they produce the same tristimulus values, regardless of the spectral power distributions of the sources.

#### Meaning of X, Y and Z

In the CIE 1931 model, Y is the luminance, Z is quasi-equal to blue (of CIE RGB), and X is a mix of the three CIE RGB curves chosen to be nonnegative (see § Definition of the CIE XYZ color space). Setting Y as luminance has the useful result that for any given Y value, the XZ plane will contain all possible chromaticities at that luminance.

The unit of the tristimulus values X, Y, and Z is often arbitrarily chosen so that Y = 1 or Y = 100 is the brightest white that a color display supports. In this case, the Y value is known as the relative luminance. The corresponding whitepoint values for X and Z can then be inferred using the standard illuminants.

#### Color matching functions

![CIE 1931 XYZ Color Matching Functions](CIE_1931_XYZ_Color_Matching_Functions.png)

The CIE's color matching functions $\overline{x}(\lambda)$, $\overline{y}(\lambda)$ and $\overline{z}(\lambda)$ are the numerical description of the chromatic response of some "observer". They can be thought of as the spectral sensitivity curves of three linear light detectors yielding the CIE tristimulus values X, Y and Z. Collectively, these three functions describe the CIE standard observer.

#### Computing XYZ from spectral data

Given a [spectral power distribution](#spectral-power-distribution), $M(\lambda)$, and three color matching functions, the X, Y and Z values are computed as the sum multiplying the SPD value with each color matching function respectively:

$$\begin{align}
X &= \int_\lambda M(\lambda)\,\overline{x}(\lambda)\,d\lambda, \\
Y &= \int_\lambda M(\lambda)\,\overline{y}(\lambda)\,d\lambda, \\
Z &= \int_\lambda M(\lambda)\,\overline{z}(\lambda)\,d\lambda
\end{align}$$

where $\lambda$ is the wavelength of the equivalent monochromatic light (measured in nanometers), and customary limits of the integral are $\lambda\in[380, 780]$ (visible light spectrum).

### Standard illuminant

A standard illuminant is a theoretical source of visible light with a [spectral power distribution](#spectral-power-distribution) that is published. Standard illuminants provide a basis for comparing images or colors recorded under different lighting.

The International Commission on Illumination (usually abbreviated CIE for its French name) is the body responsible for publishing all of the well-known standard illuminants. Each of these is known by a letter or by a letter-number combination.

https://en.wikipedia.org/wiki/Standard_illuminant

#### Illuminant D65

The D series of illuminants defined by the CIE attempts to simulate the spectral power distribution of natural daylight. D65 more specifically is a standard Illuminant roughly corresponding to the color temperature of the sky on a clear day around noon in northern Europe. D65 is very close to the color temperature 6500K, but they are not equal!

D65 is the standard illuminant we'll be using in this guide to calibrate the white point of the LEDs. Simply because it is the industry standard, and the color output most computer monitors attempt to output when set to `rgb(255, 255, 255)`.

The chromaticity coordinates of D65 are `(0.31271, 0.32902)`.

Source: https://www.waveformlighting.com/color-matching/what-is-d65-and-what-is-it-used-for

### White point

The white point of a color space is the chromaticity that represents white in that color space. For example in RGB it is the chromaticity that `rgb(255, 255, 255)` should have.

White points are often named after an illuminant, such as D65. But they are not the same thing. An illuminant defines the full spectrum of a light source, while a white point is just the chromaticity of that spectrum. For example, sRGB uses the D65 white point. But if you measure the spectrum of a monitor showing white, its spectrum composed of red, green and blue will look nothing like the D65 illuminant. Yet the two look the same to us, since they have the same chromaticity. Different spectra that look the same are called *metamers*, and the phenomenon is called *metamerism*.

The difference in spectrum matters when the light source is used to light up objects. The white will look correct when looking directly at the light. But since the spectrum is different, objects lit by that light source can look noticeably different compared to if they were lit by the reference illuminant that defined the white point, for example daylight in the case of D65. This difference is what CRI and TM-30 measure.

### CIE xyY color space - chromaticity

The concept of color can be divided into two parts: brightness and chromaticity. For example, the color white is a bright color, while the color grey is considered to be a less bright version of that same white. In other words, the chromaticity of white and grey are the same while their brightness differs. 

The [CIE XYZ color space](#tristimulus-values---cie-xyz) was deliberately designed so that the Y parameter is also a measure of the luminance of a color. The chromaticity is then specified by the two derived parameters x and y, two of the three normalized values being functions of all three tristimulus values X, Y, and Z:

$$\begin{align}
x &= \frac{X}{X+Y+Z} \\
y &= \frac{Y}{X+Y+Z} \\
z &= \frac{Z}{X+Y+Z} = 1 - x - y
\end{align}$$

That is, because each tristimulus parameter, X, Y, Z, is divided by the sum of all three, the resulting values, x, y, z, each represent a proportion of the whole and so their sum must be equal to one. Therefore, the value z can be deduced by knowing x and y, and consequently the latter two values are sufficient for describing the chromaticity of any color.

The derived color space specified by x, y, and Y is known as the CIE xyY color space and is widely used to specify colors in practice.

The X and Z tristimulus values can be calculated back from the chromaticity values x and y and the Y tristimulus value:

$$\begin{align}
X &= \frac{Y}{y}x, \\
Z &= \frac{Y}{y}(1 - x - y).
\end{align}$$

### Chromaticity diagram

Chromaticity consists of the hue and saturation of light, and does not include its luminance/brightness. The chromaticity diagram represents all the chromaticities visible to the average person. It is called the gamut of human vision. Each color is defined by a pair of coordinates, x and y. These are called the chromaticity coordinates.

![Planckian locus version of the chromaticity diagram](PlanckianLocus.png)

The first image shows the CIE 1931 xy chromaticity space, also showing the chromaticities of black-body light sources of various temperatures, or more photographically explained as white temperatures and more scientifically called the Planckian locus.

A paper on how to properly rended a chromaticity diagram can be found [here](https://eprints.whiterose.ac.uk/86672/1/aic2013_submission_511.pdf)

Another comment from the author of the Rust `colorimetry` library about getting correct RGB colors for different coordinates in the chromaticity diagram: https://github.com/harbik/colorimetry/issues/32#issuecomment-2869128861

![Chromaticity diagram with common gamut triangles marked](Chromaticity-diagram-with-common-gamuts.png)

The second image shows the CIE 1931 xy chromaticity space, including some common industry standard color gamuts, such as sRGB, DCI-P3 etc.

The curved edge of the gamut is called the *spectral locus* and corresponds to monochromatic light (each point representing a pure hue of a single wavelength). In the images you can see that the light wavelengths are printed along the curve. The straight edge on the lower part of the gamut is called the line of purples. These colors, although they are on the border of the gamut, have no counterpart in monochromatic light. Less saturated colors appear in the interior of the figure with white at the center.

A straight line between any two points on the diagram shows all the colors that can be produced by mixing these two colors. So linear interpolation can be used to smoothly fade between any two colors. If we extend this concept to three points in the diagram, we get a triangle. This triangle is called a **color gamut**. The area inside the gamut shows/contains all the colors that can be made from mixing the three colors of the corners of the triangle.

An equal mixture of two equally bright colors will not generally lie on the midpoint of that line segment. In more general terms, a distance on the CIE xy chromaticity diagram does not correspond to the degree of difference between two colors. The CIE 1960, CIE 1964, and CIE 1976 color spaces were developed, with the goal of achieving perceptual uniformity (have an equal distance in the color space correspond to equal differences in color). Although they were a distinct improvement over the CIE 1931 system, they were not completely free of distortion.

Light with a flat power spectrum in terms of wavelength (equal power in every 1 nm interval) corresponds to the point `(x, y) = (1/3, 1/3)`.

Given the shape of the chromaticity diagram, we can see that no single triangle can cover all of the surface. As a result, no color gamut can produce all possible colors. The corners of the diagram are more or less red, green and blue, so using these three base colors to form a color gamut covers the biggest area of the diagram. However, LEDs and monitors are further limited by the fact that it is technically difficult to produce things which emits pure spectral colors along the edges of the diagram.

Sources:
https://www.youtube.com/watch?v=O0nYJ0Mjx10
https://www.youtube.com/watch?v=KDiTxWcD3ZE - Very good video on color mixing, the chromaticity diagram and similar!

### RGB color space

Encodes color as three values describing the mix of red, green and blue. The three color points create a triangle in the chromaticity diagram and mixing between the three can produce any color within that triangle. Red, green and blue are chosen as the primaries since they sit at basically the corners of the chromaticity diagram, and the biggest possible triangle we can create within the chromaticity diagram therefore ends up with corners in the red, green and blue areas respectively.

There are many standardized RGB color spaces. A few examples include sRGB, Adobe RGB and Display P3. The thing that sets them apart, and what an RGB color space has to define is the following:

1. Primaries: The exact chromaticities of its red, green and blue. This defines where the three corners of the triangle end up on the chromaticity diagram, and it also defines what set of chromaticities the color space can encode.
2. White point: The exact chromaticity that the value `rgb(255, 255, 255)` should have.
3. Encoding curve: How the RGB codes map to amount of light, i.e. the gamma curve.

This means that it is not possible to say what color `rgb(255, 127, 0)` is without knowing what RGB color space it is in. If not specified, sRGB is the most commonly used RGB color space. That is for example what CSS uses.

It is important to understand RGB color spaces if one for example wants to calibrate an RGB LED strip. The three LEDs in the strip represent three custom primaries and form their own color space, that you then have to map to for example sRGB if you want to send it "regular" RGB codes and get the output you expect.

#### Gamma encoding

RGB codes are often written as `rgb(255, 127, 0)`, or something similar. This is *gamma-encoded* RGB. These values do not directly represent how intense the light from that channel should be. Humans don't interpret light linearly. Human eyes can easily notice small differences in dark tones, but much less so in bright ones. So RGB spends more of its resolution or bits on the dark end. For example code 127 in sRGB is ~21% of that channel's full brightness. This matters most when RGB is encoded with one byte per channel, so there are only 256 brightness steps per channel. For high resolution representation, such as a 32 bit float per channel, this encoding does not solve any practical problem.

RGB can be *decoded* into *Linear RGB* which does linearly represent the amount of light each channel should output. All color calculations, such as mixing, scaling, converting to XYZ must be done in linear RGB. Encoded RGB is for storage (image files etc.) and sending (network protocols, to monitors etc.), but linear RGB is for computations and mixing.

Gamma encoding is more or less specific to the RGB color space. The CIE XYZ and xyY spaces are always linear. Some other color spaces have a similar encoding curve, for example CIELAB encodes values as roughly a cube root of XYZ, but it is not called gamma and does not exist to solve the same problem (it is there to make equal steps in the color space look roughly equal).

#### XYZ <-> RGB

Light adds up in a linear space, such as XYZ. And each color space primary has its own XYZ value when at full power. So if you turn on the red and the blue channel to the max, you can get the XYZ value of the resulting color by adding the XYZ values of the red and blue primaries. In linear RGB, the channel values simply scale how much of that primary's XYZ value to use. To get the XYZ value of a linear RGB value (here represented as $R$, $G$ and $B$ with their values in the range 0 to 1) you use:

$XYZ = R * XYZ_{red} + G * XYZ_{green} + B * XYZ_{blue}$

This can be expressed as matrix multiplication. The matrix to multiply the RGB vector with is then a 3x3 matrix with one column per primary containing its XYZ value. For example, to convert a linear sRGB value to XYZ you do:

$$
\begin{bmatrix}
X \\
Y \\
Z
\end{bmatrix} =
\begin{bmatrix}
0.4124 & 0.3576 & 0.1805 \\
0.2126 & 0.7152 & 0.0722 \\
0.0193 & 0.1192 & 0.9505
\end{bmatrix}
\begin{bmatrix}
R \\
G \\
B
\end{bmatrix}
$$

Written out, that becomes:

$$
\begin{align}
X &= 0.4124 \cdot R + 0.3576 \cdot G + 0.1805 \cdot B \\
Y &= 0.2126 \cdot R + 0.7152 \cdot G + 0.0722 \cdot B \\
Z &= 0.0193 \cdot R + 0.1192 \cdot G + 0.9505 \cdot B
\end{align}
$$

Converting from XYZ to RGB is the same operation, but using the inverse matrix.

To convert between xyY and RGB, go through XYZ. The formulas for converting between XYZ and xyY are in the section about xyY.

##### Obtaining XYZ of RGB primaries

But how do we obtain the XYZ values of the primaries? We only have the chromaticity coordinates (x and y) of the three primaries and the white point.

**Step 1:** Only relative brightness matters. The color space does not define an absolute brightness. So we can choose any luminance (Y) for our white point. It is common to use $Y = 1$. We can now use the xyY -> XYZ formulas to compute the XYZ for the white point in our color space. For example in sRGB where the white point is at $(0.3127, 0.3290)$, we get an XYZ of: $(0.9505, 1, 1.0891)$.

**Step 2:** We don't know the Y value of our primaries yet, but we know the xy coordinate and can use the xyY -> XYZ formulas and leave Y unknown for now. For example here is how that would look for the red primary in sRGB:

$$
\begin{align}
X_{red} &= \frac{Y_{red}}{y_{red}} \cdot x_{red} = \frac{Y_{red}}{0.33} \cdot 0.64 = 1.9394 \cdot Y_{red} \\
Z_{red} &= \frac{Y_{red}}{y_{red}} \cdot (1 - x_{red} - y_{red}) = \frac{Y_{red}}{0.33} \cdot 0.03 = 0.0909 \cdot Y_{red}
\end{align}
$$

We do the same for the green (0.3, 0.6) and blue (0.15, 0.06) channels and get:

$$
\begin{align}
X_{green} &= 0.5000 \cdot Y_{green} \\
Z_{green} &= 0.1667 \cdot Y_{green} \\
X_{blue} &= 2.5000 \cdot Y_{blue} \\
Z_{blue} &= 13.1667 \cdot Y_{blue}
\end{align}
$$

Now the three Y values are the only unknowns.

**Step 3:** We know that adding the XYZ of the three primaries at full power together must result in the white point's XYZ: $XYZ_{white} = XYZ_{red} + XYZ_{green} + XYZ_{blue}$. This gives us:

$$
\begin{align}
X_{red} + X_{green} + X_{blue} &= X_{white} \\
Y_{red} + Y_{green} + Y_{blue} &= Y_{white} \\
Z_{red} + Z_{green} + Z_{blue} &= Z_{white}
\end{align}
$$

If we then use the sRGB values from steps 1 and 2 we get three equations:

$$
\begin{align}
1.9394 \cdot Y_{red} + 0.5000 \cdot Y_{green} + 2.5000 \cdot Y_{blue} &= 0.9505 \\
Y_{red} + Y_{green} + Y_{blue} &= 1 \\
0.0909 \cdot Y_{red} + 0.1667 \cdot Y_{green} + 13.1667 \cdot Y_{blue} &= 1.0891
\end{align}
$$

**Step 4:** Solve the three equations. Three equations with three unknowns have exactly one solution. For our sRGB example it becomes:

$$
\begin{align}
Y_{red} &= 0.2126 \\
Y_{green} &= 0.7152 \\
Y_{blue} &= 0.0722
\end{align}
$$

Put these values back in the formulas in step 2 and compute X and Z for all three primaries. These XYZ values of the three primaries are the columns of the matrix described at the beginning of this section.

### CCT - Correlated color temperature

White light is often described in terms of temperature (CCT), measured in kelvin (K). It is common to talk about a light source as warm or cold. Warm (yellowish) light has a low temperature and cold (bluish) light has a high temperature. Sunlight is around 2000K at sunrise and sunset, and around 5500K at noon. See [temperature of sunlight](#temperature-cct-of-sunlight) for details.

The CCT of a chromaticity is the temperature of the closest point on the [Planckian locus](#planckian-locus). The distance between your chromaticity coordinate (the color of your light source) and the chromaticity coordinate of its temperature point on the locus is the **tint** of the color and is called Duv. These two points form a line that is perpendicular to the Planckian locus path. This distance is not measured in the xy chromaticity diagram, but instead in the CIE 1960 diagram that uses u and v as the coordinates, hence the name Duv.

The u and v coordinates are calculated from x and y:

$$
\begin{align}
u &= \frac{4x}{-2x + 12y + 3} \\
v &= \frac{6y}{-2x + 12y + 3}
\end{align}
$$

Tint (Duv) has a sign. Positive is above the curve (towards green), and negative is below the curve (towards pink).

Color temperature only works near the Planckian locus curve. A pure green also has a closest point on the curve, but calling it a temperature is meaningless as it is not perceived as a white color to begin with. It is common to limit Duv to within ±0.05.

A good example is the common D65 white point (and illuminant). It has a CCT of about 6504K and a Duv of about +0.003, so it lies slightly on the green side of the curve.

CCT is [a mathematical concept], defined with the CIE 1931 observer, and should not be calculated with any other observer.

[a mathematical concept]: https://github.com/harbik/colorimetry/issues/54#issuecomment-2891969900

#### Planckian locus

A black body is an idealized object that absorbs all light that hits it, so the light it gives off depends only on its temperature. The Planckian locus (or black body locus) is the path that maps out the chromaticity of this idealized incandescent black body as the black body temperature changes.

At low temperatures it is deep red, and then it progresses through orange, yellow, white and finally towards blue as the temperature rises. This creates a path that starts out in the red corner of the chromaticity diagram and curves via the white center and towards the blue corner.

#### Temperature (CCT) of sunlight

The surface temperature of the sun is around 5800K. The sun is not a perfect black body, so its CCT does not exactly match its surface temperature, but it is pretty close. It is common to refer to the sun as having a CCT of just under 6000K.

On earth the sunlight changes during the day. It's warm reddish around 2000K during sunrise and sunset, and around 5500K around noon. The reason for this is that the sunlight is scattered slightly when it hits the air molecules in our atmosphere. The air molecules scatter blue light roughly 4 times as red light. This is why the sky is blue: What we perceive as the sky is (mostly blue) sunlight that has bounced on air molecules.

The reason why sunrise and sunset is much warmer (more red) is because the sunlight has to travel through a lot more air before it reaches you, so a larger proportion of the blue light has been scattered away, and so far away from you that this blue light never reaches your eyes.

Daylight is commonly said to be 6500K (hence the D65 illuminant). Daylight is the mix of the 5500K noon sunlight plus skylight, which is the blue light from the sky.

## Light measuring hardware

### Spectrometer

A spectrometer measures *relative* intensity of light as a function of wavelength. In general a spectrometer is built from the following components, if we follow how the light enters it and becomes a digital reading:

1. **Slit:** A narrow opening that lets in a thin line of light. The sensor sees this line once for every wavelength in the incoming light, each at a different position thanks to the grating. The narrower the slit, the thinner the lines and the easier it is to tell nearby wavelengths apart. The downside of a narrow slit is that it lets in less light which can make it harder to measure weaker light sources.
2. **Collimating lens:** *(optional)* Makes the spreading cone of light from the slit into a parallel beam, so that all light hits the grating at the same angle. This matters because the direction in which light leaves the grating depends on both the wavelength and the angle it arrives at. With a parallel beam, the direction depends only on the wavelength. High end spectrometers have this lens, or a curved mirror performing the same task. Simple DIY spectrometers often leave this component out, and rely on the light being almost parallel anyway due to the grating sitting far enough from the slit.
3. **Grating:** A surface with very fine evenly spaced lines, which sends each wavelength that hits it off in a slightly different direction. This is what separates the line of light from the slit into one line per wavelength. There are gratings that reflect light, and those that let it through.
4. **Lens:** Focuses the light, so that each wavelength becomes a sharp line on the sensor. In a DIY spectrometer built from a webcam, this is the webcam's own lens.
5. **Sensor:** A camera sensor or similar light intensity sensors spread out in a row or matrix. Since each wavelength leaves the grating at its own angle, each wavelength lands on a different part of the sensor. This allows reading the intensity of each incoming wavelength.

![a spectrometer with a diffraction grating and a CCD camera](spectrometer.png)

The output of a [calibrated](#calibrating-a-spectrometer) spectrometer is a *relative* [spectral power distribution](#spectral-power-distribution).

You can actually make a decent makeshift spectrometer with a DVD as a grating, a webcam as sensor and a slit in a black box to let in a thin line of light. There are a bunch of tutorials and videos for this online. Here are a few:

* https://hackaday.io/project/28529-portable-dvd-spectroscope
* https://www.youtube.com/watch?v=MgogwcXUIoc

#### Calibrating a spectrometer

To be written

### Spectroradiometer

A spectroradiometer is a spectrometer that is also calibrated for absolute light intensity. So the measured light at each wavelength has a unit, usually watts per square meter per nanometer (W/m²/nm), instead of just being relative to the other wavelengths.

These tools are prohibitively expensive, and in the end, we don't really need the intensity of the light to compute the chromaticity differences we need to calibrate the LEDs. A calibrated spectrometer is enough.

### Photometer/Radiometer

Both tools measure the total amount of light, without telling you what wavelengths it consists of. A radiometer measures the physical power of the light (irradiance, in W/m²). A photometer measures how bright the light is to the human eye (illuminance, in lux).

Since these tools don't measure the color of light, we have no use for these in this guide. I just wanted to mention the terms since there are so many gadgets with very confusingly similar names.

Sources:

https://www.alliedscientificpro.com/blog/welcome-to-our-blogs-1/spectrometer-spectro-radiometer-spectro-photometer-photometer-radiometer-what-is-the-difference-115

## Performing color calibration

Color calibration of a monitor or a single LED boils down to two separate calibrations:
1. White point calibration and
2. Color gamut calibration

First you must build/obtain a [spectrometer](#spectrometer). Because you will need to analyze the spectrum of light produced by the LEDs to be able to know what they actually output.

### White point calibration

First define a target color point. We'll use [Illuminant D65](#illuminant-d65) as it is an industry standard for this. And we define it in RGB as $\{R_{target} = 1.0, G_{target} = 1.0, B_{target} = 1.0\}$.

Then program the LEDs to output the RGB code that I *want* to match my target color point. In this case this is full on on all channels (`rgb(255, 255, 255)`).

Now measure the spectrum that the LEDs output with the spectrometer and obtain a relative [SPD](#spectral-power-distribution).

Compute the CIE XYZ values for the spectrum and then from that the CIE xyY coordinates and from that the RGB values. The Y here will be nonsensical since we only have a relative SPD. So the same holds for RGB, the absolute values for each color channel has no value, only their relationship to each other. But we only care about the chromaticity anyway, so this is fine! We call these $R_{actual}, G_{actual}, B_{actual}$. *[Open question I don't have the answer to yet: Can I just skip the CIE XYZ -> CIE xyY steps. There are color matching functions for RGB that goes directly from SPD -> RGB. Are these equally good?]*

Compute compensation factors ($C_r, C_g, C_b$) for each color channel to make their actual output equally strong. The compensation factors above are the factors you would need to multiply your desired RGB values with before sending them to the LEDs in order to have them output something close to the chromaticity of the RGB value you expected:

$$\begin{align}
C_r &= \frac{R_{target}}{R_{actual}},\\
C_g &= \frac{G_{target}}{G_{actual}},\\
C_b &= \frac{B_{target}}{B_{actual}}\\
\end{align}$$

In order to avoid clipping (all output values are already set to their max), we need to make sure all these factors stay in the range $[0, 1]$ but keep their relationship. We want to keep as much brightness as we can, so the brightest channel should stay at value $1.0$. Find the largest compensation factor: $C_{max} = max(C_r, C_g, C_b)$. Scale down all compensation factors with the largest value:

$$\begin{align}
C_{sr} = C_r / C_{max},\\
C_{sg} = C_g / C_{max},\\
C_{sb} = C_b / C_{max}\\
\end{align}$$

Now add $C_{sr}, C_{sg}, C_{sb}$ to your program code and scale all your RGB values with these constants before sending the the value off to the LEDs. Now they should be white point calibrated. Meaning that when you try to emit white, it should actually be pretty close to a the light from the sun on a clear day at noon.

#### Example

You measure a relative SPD that gives you the RGB values:

$$\begin{align}
R_{actual} &= 0.9,\\
G_{actual} &= 0.8,\\
B_{actual} &= 0.7
\end{align}$$

We get the compensation factors:

$$\begin{align}
C_r &= 1.0/0.9 = 1.111...,\\
C_g &= 1.0/0.8 = 1.25,\\
C_b &= 1.0/0.7 = 1.429...\\
\end{align}$$

And we scale them:

$$\begin{align}
C_{max} &= max(C_r, C_g, C_b) = 1.429...,\\
C_{sr} &= C_r / C_{max} = 0.778...,\\
C_{sg} &= C_g / C_{max} = 0.875,\\
C_{sb} &= C_b / C_{max} = 1.0\\
\end{align}$$

So to whitepoint calibrate your RGB values in software before sending them to the actual LED you need to multiply the red channel value with 0.778 and the green channel value with 0.876.

### Color gamut calibration

Color gamut calibration in short consists of:
  * Carry out white point calibration - This sets sample luminaire to a good default state.
  * Measure and calibrate each primary color in the gamut (red, green and blue).

Color gamut calibration is very similar to white point calibration. But instead of defining a white target somewhere in the middle of the gamut and computing compensation factors for moving the output value towards that target, we define targets for all three corners of the gamut (red, green and blue), measure our corresponding three primary LED channels and compute a matrix $M$ such that when multiplying an input RGB vector to it, the output is an RGB vector that is color calibrated for this particular LED and gamut triangle.

$$\begin{align}
RGB_{target} = [M] * RGB_{actual}
\end{align}$$

In this formula $RGB_{input}$ is the RGB color you *want* to have and $RGB_{output}$ is the RGB color code you actually write to the LEDs. With a correctly computed $M$ the color emitted from the LEDs should be very similar to the color defined in $RGB_{input}$

Start by defining the three target color values to calibrate towards. Each corner of the gamut triangle. Since we work in the RGB color space, and our LEDs have the same primary colors, these values are simply the max saturated values on each channel:

$$
\{R_{target_r} = 1.0, B_{target_r} = 0.0, G_{target_r} = 0.0\}, \\
\{R_{target_b} = 0.0, B_{target_b} = 1.0, G_{target_b} = 0.0\}, \\
\{R_{target_g} = 0.0, B_{target_g} = 0.0, G_{target_g} = 1.0\}
$$

*[Open question: Should the above targets be white point adjusted first? Meaning that $R_{target_r} = C_{sr}$ etc, instead of just $1.0$ or $0.0$]*

Measure the spectrum of each LED channel fully turned on and the other two turned off. This gives you three spectrums and as a result three RGB vectors. We name these nine values:

$$\begin{align}
\{R_{actual_r}, B_{actual_r}, G_{actual_r}\},\\
\{R_{actual_b}, B_{actual_b}, G_{actual_b}\},\\
\{R_{actual_g}, B_{actual_g}, G_{actual_g}\}
\end{align}$$

With the formula above, if you expand the matrix multiplication, you now have an equation system with nine formulas and nine variables. The equation system is *completely specified*:

$$\begin{align}
R_{target_r} &= M_{11}R_{actual_r} + M_{12}G_{actual_r} + M_{13}B_{actual_r},\\
G_{target_r} &= M_{21}R_{actual_r} + M_{22}G_{actual_r} + M_{23}B_{actual_r},\\
B_{target_r} &= M_{31}R_{actual_r} + M_{32}G_{actual_r} + M_{33}B_{actual_r},\\
R_{target_g} &= M_{11}R_{actual_g} + M_{12}G_{actual_g} + M_{13}B_{actual_g},\\
G_{target_g} &= M_{21}R_{actual_g} + M_{22}G_{actual_g} + M_{23}B_{actual_g},\\
B_{target_g} &= M_{31}R_{actual_g} + M_{32}G_{actual_g} + M_{33}B_{actual_g},\\
R_{target_b} &= M_{11}R_{actual_b} + M_{12}G_{actual_b} + M_{13}B_{actual_b},\\
G_{target_b} &= M_{21}R_{actual_b} + M_{22}G_{actual_b} + M_{23}B_{actual_b},\\
B_{target_b} &= M_{31}R_{actual_b} + M_{32}G_{actual_b} + M_{33}B_{actual_b}
\end{align}$$

... [To be solved] ...

Now when you have the white point compensation factors, $C_{sr}, C_{sg}, C_{sb}$, and your matrix $M$ for these particular LEDs, add these constants to your program and transform every RGB LED like the following:

$$
\begin{bmatrix} R_{output} \\ G_{output} \\ B_{output} \end{bmatrix} =
[M]
\begin{bmatrix} C_{sr} R_{input} \\ C_{sg} G_{input} \\ C_{sb} B_{input} \end{bmatrix}
$$

Where $\{R_{input}, G_{input}, B_{input}\}$ is the RGB color you *want* to display, and the computed $\{R_{output}, G_{output}, B_{output}\}$ is the RGB code you actually set your LEDs to.

Sources:
https://www.led-professional.com/resources-1/articles/avoiding-brightness-and-color-mismatch-with-proper-rgb-gamut-calibration


https://www.dpreview.com/articles/2187587772/intro-to-colorimetry-how-colorimeters-work
https://www.dpreview.com/articles/6848926575/intro-to-color-calibration-how-monitor-calibration-actually-works

