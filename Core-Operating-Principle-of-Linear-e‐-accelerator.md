## 1. First: Electrons Leave the Photocathode

A laser pulse hits the photocathode and releases electrons through the photoelectric effect. Initially, we have a group of electrons moving in the same direction.

Imagine $1000$ electrons released over a relatively long time interval. They form an **electron bunch**. There is a problem, though: electrons have a negative charge, so they repel each other. This is called the **space-charge effect**:

* Electrons at the back repel electrons in front.
* Electrons at the front repel electrons behind.
* The bunch tends to expand, both longitudinally and transversely.

The shorter and denser the bunch, the stronger these effects become. That's why simply generating an extremely short bunch at the cathode is not necessarily a good idea.

> **Note on S-band:** S-band is a designation from the historical classification of microwave radio-frequency bands. The letter designations (L, S, C, X, etc.) originated in radar and microwave engineering, particularly during World War II.
>
> The frequency ranges are approximately:
>
> | Band | Frequency range |
> | :--- | :--- |
> | **L-band** | $1\text{--}2\text{ GHz}$ |
> | **S-band** | $2\text{--}4\text{ GHz}$ |
> | **C-band** | $4\text{--}8\text{ GHz}$ |
> | **X-band** | $8\text{--}12\text{ GHz}$ |
> | **Ku-band** | $12\text{--}18\text{ GHz}$ |
> | **K-band** | $18\text{--}27\text{ GHz}$ |
> | **Ka-band** | $27\text{--}40\text{ GHz}$ |

## 2. What is an RF Accelerating Field?

Now we introduce the first accelerating structure. It is a metallic structure in which an electromagnetic wave travels along the accelerator axis. In this case, it is an S-band structure, meaning that the RF frequency is approximately $3\text{ GHz}$.

The electric field oscillates periodically:

* During one part of the RF cycle, it accelerates electrons forward.
* During another part, it decelerates them.
* Between these regions, there are phases where the longitudinal electric field is zero.

Think of it as a periodically changing electric field that electrons encounter as they travel through the accelerator. Importantly, electrons arriving at different RF phases experience different accelerating voltages.

## 3. What is the Zero-Crossing Phase?

This is the most important part of **velocity bunching**. Imagine plotting the accelerating electric field against RF phase. At the zero-crossing point, the electric field changes from decelerating to accelerating.

For simplicity, let's assume the field behaves like a sine wave:

$$
E(\phi) = E_0 \sin(\phi)
$$

At the zero crossing:

$$
E(0) = 0
$$

But immediately after that point, the field becomes positive and accelerates electrons. Now imagine that our electron bunch arrives at this phase. It has three parts:

* **Head:** electrons at the front.
* **Centre:** electrons in the middle.
* **Tail:** electrons at the back.

Because the bunch has a finite duration, these electrons arrive at slightly different RF phases. Consequently, they experience different electric fields.

## 4. How Does the Bunch Become Shorter?

Here is the trick. We inject the bunch near the zero-crossing phase, on the accelerating side of the RF wave.

* The **head** arrives slightly earlier, when the accelerating field is relatively weak.
* The **tail** arrives slightly later, when the accelerating field is stronger.

Therefore:

| Part of bunch | Accelerating field | Result |
| :--- | :--- | :--- |
| **Head** | Weaker | Gains less energy |
| **Centre** | Intermediate | Gains intermediate energy |
| **Tail** | Stronger | Gains more energy |

As a result, the tail receives a larger velocity increase than the head. The tail starts catching up with the head, and the distance between them decreases: the bunch gets shorter! This is **velocity bunching**.

## 5. Why Does the Bunch Need to be Sub-Relativistic?

This is another important detail. When electrons are relativistic, their velocity is already very close to the speed of light ($c$). For example:

* At $100\text{ keV}$, electron velocity is approximately $0.55c$.
* At $1\text{ MeV}$, approximately $0.94c$.
* At $10\text{ MeV}$, approximately $0.999c$.

Notice something interesting: at low energies, increasing electron energy produces a substantial increase in velocity. At high energies, even a substantial energy increase produces only a tiny change in velocity.

Therefore, **velocity bunching works much more effectively when electrons are still relatively slow.** If we tried to perform the same operation on highly relativistic electrons, the tail would gain more energy, but its velocity would barely increase relative to the head—it would not catch up effectively. That is why the compression is performed in the first accelerating structure while electrons are still sub-relativistic.

> # Classical vs. Relativistic Mechanics & Velocity Bunching
>
> > **Core Concept:** An electron's energy and velocity are **not** interchangeable. At relativistic energies, an electron gains massive amounts of energy and momentum while traveling at virtually the same speed.
>
> ---
>
> ## 1. Classical vs. Relativistic Kinetic Energy
>
> * **Classical Mechanics:**
>   $$E_k = \frac{1}{2}mv^2$$
>   * Increasing energy requires velocity to increase (assuming constant mass).
>   * Breaks down as electrons approach the speed of light ($c$).
>
> * **Relativistic Mechanics:**
>   $$E_k = (\gamma - 1)mc^2$$
>   where the Lorentz factor is:
>   $$\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$$
>
> * **Variables:**
>   * $m$: Electron rest mass
>   * $v$: Electron velocity
>   * $c$: Speed of light
>   * $\gamma$: Lorentz factor (nonlinear relationship between velocity and energy)
>
> ---
>
> ## 2. Accelerating an Electron
>
> As kinetic energy increases, velocity approaches an asymptotic limit ($c$):
>
> | Kinetic Energy ($E_k$) | Velocity ($v$) |Lorentz Factor ($\gamma$) |
> | :--- | :--- | :--- |
> | 10 keV | $0.195\,c$ |
> | 100 keV | $0.548\,c$ |
> | 500 keV | $0.863\,c$ | 2.00 |
> | 1 MeV | $0.941\,c$ | 2.96 |
> | 5 MeV | $0.996\,c$ | 10.78 |
> | 10 MeV | $0.999\,c$ | 20.57 |
> | 50 MeV | $0.99995\,c$ | 98.85 |
>
> * **10 keV $\rightarrow$ 100 keV:** Considerable velocity increase.
> * **100 keV $\rightarrow$ 1 MeV:** Still produces a substantial velocity increase.
> * **10 MeV $\rightarrow$ 50 MeV:** $+40\text{ MeV}$ of energy produces very little velocity change.
>
> ---
>
> ## 3. Where Does the Energy Go?
>
> * **Not into mass:** Rest mass ($m$) remains constant.
> * **Into relativistic energy & momentum:** Both increase substantially as the Lorentz factor ($\gamma$) grows.
>
> * **Accelerator Implication:** A high-energy electron beam can be accelerated to hundreds of MeV or even GeV without its velocity significantly exceeding its previous value.
>
> ---
>
> ## 4. Why This Matters for Velocity Bunching
>
> Consider an electron bunch inside an RF field with two electrons:
> * **Electron A:** At the head of the bunch.
> * **Electron B:** At the tail of the bunch (receives more energy from the RF field).
>
> * **At Low Energies (Effective Bunching):**
>   * Additional energy produces a significant velocity increase.
>   * Electron B catches up with Electron A.
>
> * **At High Energies (Ineffective Bunching):**
>   * Additional energy produces very little velocity increase.
>   * Electron B cannot catch up effectively.
>
> * **Design Rule:** Velocity bunching must be performed in the **first accelerating structure**, while the electrons are still relatively slow.

## 6. What Happens After Compression?

Once the bunch has been compressed, it continues accelerating. The accelerator uses a second travelling-wave structure. At this stage, the goal is primarily to increase the electron energy.

As electrons become relativistic:

* Their velocity approaches the speed of light.
* Their longitudinal velocity differences become much smaller.
* The bunch length becomes relatively stable.
* The beam can be accelerated to the desired energy.

> **Important Trade-off:** Velocity bunching also introduces an energy spread because different parts of the bunch receive different accelerating kicks. The subsequent acceleration and RF phase must be chosen carefully to manage this spread.

## 7. The Whole Process in One Picture

Imagine the following sequence:

```text
PHOTOCATHODE
     |
     |  Laser pulse
     v
 [ Long electron bunch ]
     |
     |  First S-band structure
     |  Velocity bunching
     v
 [ Short electron bunch ]
     |
     |  Second S-band structure
     |  Further acceleration
     v
 [ High-energy electron bunch ]
```

The essential distinction is:

* **Acceleration:** increases the kinetic energy of electrons.
* **Velocity bunching:** makes electrons at the back catch up with electrons at the front.
* **Compression:** reduces the temporal duration and longitudinal length of the bunch.

One final thing worth remembering: velocity bunching is not simply a side effect of acceleration. It is an intentionally engineered process in which we choose the RF injection phase to manipulate the longitudinal velocity distribution of the electrons. The accelerator is effectively using its own RF electric field as a mechanism to squeeze the electron bunch while accelerating it.