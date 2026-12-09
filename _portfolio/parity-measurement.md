---
title: "Parity Measurement of Bosonic Modes"
excerpt: "Does an oscillator hold an even or an odd number of quanta? Reading out the parity of a trapped ion's motion in a single shot with phase-modulated sideband pulses."
collection: portfolio
order: 3
thumbnail: /images/publications/parity-measurement-thumb.webp
image: /images/publications/parity-measurement-bloch.webp
image_alt: "Animation of a phase-modulated sideband pulse. Left, the drive phase steps along a smooth curve over about five pi-times. Right, one Bloch sphere per motional level n from 0 to 5, each rotating between spin down with n quanta and spin up with n minus 1 quanta at its own Rabi frequency; by the end, every odd n has reached spin up and every even n is back at spin down."
image_caption: "One phase-modulated sideband pulse. Each motional level *n* rotates between \\|↓, *n*⟩ and \\|↑, *n*−1⟩ at its own Rabi frequency, and the phase φ(*t*) (left) is shaped so that odd *n* end in \\|↑⟩ and even *n* return to \\|↓⟩."
---

The parity of a bosonic mode — whether it holds an even or an odd number of quanta — is one of the most useful things to know about it. Measured after a displacement, it gives the Wigner function point by point, and it is the error syndrome of bosonic codes such as cat codes. Reading it out means mapping it onto a qubit. Existing schemes typically rely on a dispersive shift of the qubit frequency or on a second motional mode. This project develops a direct, single-shot alternative for the motion of a trapped ion.

In [*Robust single-shot parity measurement of a bosonic mode*](/publication/2026-12-04-robust-single-shot-parity-measurement) (arXiv:2612.08274), we map the parity onto the ion's spin with phase-modulated sideband pulses, and work out how fast such a mapping can be. Because the pulses use the exact matrix elements of the resonant first sideband, the protocol needs neither a dispersive shift nor a second mode, and it stays valid beyond the Lamb-Dicke regime. In experiments on one motional mode of a trapped ion, the measured parity contrast matches the independently measured heating rate with no free parameters.

The same mappings open the way to spin-parity iSWAP gates, SNAP gates and joint-parity measurements of several modes. I presented this work as a [poster](/talks/2026-10-26-les-houches-parity-poster/) at the Les Houches Cold Atoms 2026 school.
