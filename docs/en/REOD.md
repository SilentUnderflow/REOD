# REOD: distributed spacetime reconstruction through distributed observation

Pablo Ferreira Mendes Cunha (SilentUnderflow) · Working version 0.2 · December 26, 2026

*Também disponível em [português](../pt-BR/REOD.md).*

## Abstract

This work proposes REOD (Distributed Spacetime Reconstruction through Distributed Observation), a conceptual investigation into using several observation points to study the history of a single astronomical object. Because light travels at a finite speed, observers at different distances simultaneously receive light that left the object at different epochs. The hypothesis is that these records, once corrected and ordered by emission epoch, can be combined into a more complete representation of the object's evolution. The proposal starts from a three-point model: an observer (A), an intermediate point (B), and an object (C). It compares passive reflection with active observation and discusses the Earth observed from afar. The text records the author's original reasoning, compares it with established physics, and identifies limits and open questions. No simulation has been carried out to date.

**Keywords:** distributed observation; light-travel time; light cone; light echo; astronomy.

## 1 Introduction

### 1.1 Origin of the idea

The proposal grew out of a question the author asked: would it be possible to read the sky and make it go back in time, through statistics or projected images of the objects that were there in a chosen period? From the start, the author suspected that the exact date of an event might be impossible to prove.

The question can be approached in two ways. The first is to calculate where celestial bodies were, from their orbits and motions. The second is to observe the past directly, through light that is still arriving. REOD follows the second and adds a question of its own: what changes when the object is observed from more than one place?

### 1.2 Research problem

> If different observers, in different regions of space, receive light from the same object at different times, can these observations be combined to build a more complete and physically consistent representation of that object's history?

### 1.3 Hypothesis

A network of observers distributed in space, able to record and transmit data, can provide observations of the same object that correspond to different emission epochs. Comparing these records, after geometric, temporal, and relativistic corrections, may allow the object's evolution to be studied. This is a working hypothesis and has not been tested.

### 1.4 Objectives

**General objective:** to investigate whether, and under what conditions, distributed observation adds information about an object's history compared with a single observer.

**Specific objectives:**

1. Formalize the geometry and light-travel times of the A/B/C model.
2. Distinguish passive reflection from active observation with data transmission.
3. Define a simulation roadmap, from basic geometry to relativistic and instrumental constraints.
4. Separate established physics from the author's exploratory ideas throughout the text.

## 2 Theoretical background

### 2.1 Light-travel time

In a vacuum, light travels at 299,792,458 m/s. For an object at a distance d, in flat and static space, the light received at a given instant left the object at an earlier one:

```math
t_{\text{emission}} = t_{\text{reception}} - \frac{d}{c}
```

Every astronomical observation is therefore an observation of the past. An object 1,000 light-years away is seen as it was about 1,000 years ago.

### 2.2 Light cone and causality

An observer only receives information from events on or inside their past light cone. No arrangement of mirrors, telescopes, or transmitters gets around this limit or transmits information faster than light.

![Past and future light cones of an observation event P](../../assets/reod-light-cone.svg)

### 2.3 Relativistic and cosmological corrections

Observers in motion or in gravitational fields require corrections from special and general relativity, such as time dilation, the Doppler effect, and the Shapiro delay. For distant galaxies, the expansion of the Universe also changes the relation between distance and time:

```math
1 + z = \frac{\lambda_{\text{obs}}}{\lambda_{\text{emit}}} = \frac{a(t_{\text{obs}})}{a(t_{\text{emit}})}
```

In these cases the simple relation between distance and time in section 2.1 no longer holds, and a cosmological model is needed.

### 2.4 Related work

Parts of the REOD idea already exist in astronomy, in separate techniques. The literature review is still at an early stage.

| Technique | What has been done | Relation to REOD |
| --- | --- | --- |
| Light echo | [Krause et al. (2008)](https://www.arxiv.org/abs/0805.4557) obtained the spectrum of the Cassiopeia A supernova more than three centuries after its direct light passed Earth, using scattered light | A natural object plays the role of point B |
| Echoes from several directions | [Rest et al. (2011)](https://arxiv.org/abs/1003.5660) used echoes from different dust clouds and concluded that the same supernova was asymmetric | Several B points show the object from different angles |
| Gravitational lensing | [Kelly et al. (2016)](https://arxiv.org/abs/1512.04654v2) observed the reappearance of supernova Refsdal, which models had predicted | Light from the same event arrives at different times along different paths |
| Observation from two points | [Kaiser et al. (2008)](https://link.springer.com/doi/10.1007/s11214-007-9277-0) describe the STEREO mission, with one spacecraft ahead of Earth and another behind | A real network of active observers of one object, the Sun |
| Radio telescope network | The [Event Horizon Telescope (2019)](https://dspace.mit.edu/handle/1721.1/133292.2) collaboration combined antennas on a global scale to image the black hole in M87 | Separate records form a single observation |
| Solar gravitational lens | [Turyshev et al. (2020)](https://arxiv.org/abs/2002.11871v2) study the use of the Sun as a lens to image exoplanets | A possible route around the resolution problem (section 5.3) |

What REOD sets out to investigate is the combination of these possibilities with a specific focus: ordering the records by emission epoch to reconstruct the object's history. Whether this focus is original still has to be confirmed by a full literature review.

## 3 The REOD proposal

This section presents the author's reasoning as it was conceived, followed by what established physics says about each point.

### 3.1 The A/B/C model

- **A, main observer:** initially, the Earth.
- **B, intermediate point:** a station, a telescope, or any object able to reflect light with some precision.
- **C, observed object:** a planet, a star, a galaxy or, as a special case, the Earth itself.

Light can travel from C to A directly or by way of B. The indirect path is never shorter, and its delay relative to the direct one is:

```math
\Delta t = \frac{d_{CB} + d_{BA} - d_{CA}}{c} \ge 0
```

![A/B/C observation model, with the direct path and the path through B](../../assets/reod-abc-model.svg)

### 3.2 First idea: the triangle

**The author's reasoning.** If a planet is two light-years away, it is seen as it was two years ago. By placing a third point in space and forming a triangle, it might be possible to see it as it was four years ago, just through the change in perspective.

**Analysis.** The intuition is correct in one sense: if the path through B adds up to four light-years, the image that arrives along it shows the planet as it was four years ago. The effect comes from the length of the path, not from the viewing angle. For an observer who was already following the planet directly, however, that image is not new: the direct light from the same epoch arrived two years earlier.

### 3.3 Second idea: B closer to the object

**The author's reasoning.** If B is closer to C, the object would be seen in a more up-to-date state, as if time were being projected toward the present. The author called this effect a "temporal dysfunction of time" (in the original, *"disfunção temporal do tempo"*).

**Analysis.** At B, the statement is true: a nearby observer receives more recent light. The advantage is lost in transmission, because the message from B to A also travels at the speed of light at most. A does not get the news before the direct light. The delay is caused by the finite speed of light, not by a change in time itself.

### 3.4 Third idea: B can be any object

**The author's reasoning.** Point B does not have to be a space station. It can be an object that is already there and reflects light.

**Analysis.** This is the point of the proposal with the strongest support in real observations. Clouds of interstellar dust already play this role in light echoes (Krause et al., 2008; Rest et al., 2011). Because the cloud was already in place, it returns light from an event that nobody recorded with modern instruments when the direct light passed.

### 3.5 Fourth idea: observing the Earth itself

**The author's reasoning.** A distant object, pointed at the Earth, could record the planet and transmit the recording back.

**Analysis.** Suppose an observatory were already 500 light-years away. Light from the Earth would take 500 years to reach it, and the transmission would take another 500 years to return. The recording would show the Earth about 1,000 years before it was received. The case is physically consistent, but it depends on the observatory already being in place (section 5.1).

![Timeline of the hypothetical observation of the Earth from 500 light-years](../../assets/reod-earth-500ly-timeline.svg)

### 3.6 Fifth idea: what to transmit

**The author's reasoning.** The result depends on what is transmitted. The author left open whether the final projection would be in numbers, in images, or in positions in space.

**Analysis.** This distinction separates two kinds of point B:

| Characteristic | Passive reflection | Active observation |
| --- | --- | --- |
| Role of B | Redirects the light that reaches it | Records, timestamps, and transmits the data |
| Data obtained | Only the reflected light, greatly weakened | Image, spectrum, brightness, and position |
| Can be a natural object | Yes | No |
| Keeps records | No | Yes |

The three forms of projection can coexist: positions and epochs as numbers, with associated images where resolution allows.

### 3.7 From the idea to the network

With N observers, each record is given an estimated emission epoch:

```math
t_{\text{emission},k} \approx t_{\text{obs},k} - \frac{\lVert \mathbf{r}_k(t_{\text{obs},k}) - \mathbf{r}_C(t_{\text{emission},k}) \rVert}{c}
```

Ordered by this epoch, the records form a timeline of the object. That timeline is the product REOD aims to build.

![Artistic illustration of a distributed observation network](../../assets/reod-distributed-network.png)

*Artistic illustration generated with AI. It does not represent a real mission.*

## 4 Planned methodology

The research will be theoretical and computational, with Python simulations on synthetic data. All stages are planned; none has been completed.

1. **Basic geometry:** define A, B, and C in three dimensions and calculate distances and light-travel times.
2. **Path comparison:** calculate the delay between the direct and indirect paths.
3. **Timeline:** separate emission, reception at B, recording, transmission, and reception at A.
4. **Architecture:** compare passive reflectors with active observatories.
5. **Distributed observers:** vary distances and positions and compare the epochs represented.
6. **Multiple observations:** test alignment methods with N observers.
7. **Physical refinement:** include motion, relativity and, where necessary, cosmology.
8. **Instrumental feasibility:** include resolution, sensitivity, aperture, and noise.

**Proposed evaluation criterion.** The hypothesis gains support if the network recovers the evolution of a simulated object with a smaller error than a single observer at A, for the same total observing time. If the error is equal or larger, the hypothesis does not hold in that scenario.

## 5 Limitations and open questions

### 5.1 The launch limit

An observatory sent from the Earth travels slower than light and never catches up with light that has already left. If it observes the Earth, it will only record what happened after launch. If it observes another object, it will not receive light from it older than the light already reaching the Earth at departure.

This limit does not rule out the proposal, but it defines where it can yield results:

- natural reflectors that are already in place, such as the clouds behind light echoes;
- viewing angles the Earth does not have;
- records of periods when nobody was observing from A;
- networks installed now for future use.

### 5.2 Time and angle are mixed

Two observers in different places see different epochs and also different sides of the object. A change between the records may be evolution or only perspective. Separating the two effects is one of the central problems of the method.

### 5.3 Resolution and amount of light

Diffraction limits the smallest visible detail, according to the Rayleigh criterion:

```math
\theta \approx 1.22 \, \frac{\lambda}{D}
```

In visible light (550 nm) and at 500 light-years, distinguishing 10 km details on the Earth would require an aperture of about 317,000 km. For 1 m details, it would be about 21 times the distance between the Earth and the Sun.

The energy flux received also falls with the square of the distance:

```math
F = \frac{L}{4\pi d^2}
```

### 5.4 Other limitations

- Sparse records do not form a continuous video of the past.
- Keeping clocks synchronized over interstellar distances is an unsolved engineering problem.
- REOD does not propose time travel or faster-than-light communication.

### 5.5 Open questions

1. What distance between observers is needed to capture changes in planets, stars, and galaxies?
2. Which known natural reflectors could serve as point B?
3. How can an object's evolution be separated, in the data, from a change in perspective?
4. Should the output be numerical, visual, or spatial for each type of object?
5. Could the same architecture help reconstruct the evolution of a galaxy?

## 6 Final remarks

REOD brings together in a single question phenomena that astronomy usually treats separately: the delay of light, indirect paths, and observation from several points. Of the author's ideas, the most promising at this stage is the use of objects already in space as point B, because real observations support it. The idea of sending an observatory to see the Earth's past runs into a clear physical limit, but remains valid as a thought experiment.

The next step is the first stage of the methodology: simulating the geometry of A, B, and C and checking the light-travel times.

## Statement on the use of artificial intelligence

Generative artificial intelligence tools were used to discuss the idea, suggest the name REOD, organize and translate the text, and search for references. The questions and intuitions identified in section 3 as the author's reasoning are those of Pablo Ferreira Mendes Cunha, who is responsible for the final content.

## References

EVENT HORIZON TELESCOPE COLLABORATION. First M87 Event Horizon Telescope results. I. The shadow of the supermassive black hole. *The Astrophysical Journal Letters*, 2019. DOI: 10.3847/2041-8213/ab0ec7. [Record](https://dspace.mit.edu/handle/1721.1/133292.2).

KAISER, M. L. et al. The STEREO mission: an introduction. *Space Science Reviews*, v. 136, p. 5–16, 2008. DOI: 10.1007/s11214-007-9277-0. [Article](https://link.springer.com/doi/10.1007/s11214-007-9277-0).

KELLY, P. L. et al. Deja vu all over again: the reappearance of supernova Refsdal. *The Astrophysical Journal Letters*, v. 819, L8, 2016. DOI: 10.3847/2041-8205/819/1/L8. [arXiv](https://arxiv.org/abs/1512.04654v2).

KRAUSE, O. et al. The Cassiopeia A supernova was of type IIb. *Science*, 2008. DOI: 10.1126/science.1155788. [arXiv](https://www.arxiv.org/abs/0805.4557).

REST, A. et al. Direct confirmation of the asymmetry of the Cas A supernova with light echoes. *The Astrophysical Journal*, v. 732, n. 1, art. 3, 2011. DOI: 10.1088/0004-637X/732/1/3. [arXiv](https://arxiv.org/abs/1003.5660).

TURYSHEV, S. G. et al. Direct multipixel imaging and spectroscopy of an exoplanet with a solar gravity lens mission. arXiv:2002.11871, 2020. [arXiv](https://arxiv.org/abs/2002.11871v2).
