Welcome to the radis wiki!

![](https://github.com/radis/radis/blob/develop/docs/radis_ico.png?raw=true)

# Development Plan

We're still working on crafting our development plan. In the meantime see : 

- the [Long term TODO List](https://github.com/radis/radis/issues/53) 

- Extension to non-Voigt profiles / line-mixing. These are particularly important at high pressure. See for instance [Alberti 2015](https://orbit.dtu.dk/files/117613974/INFUB_Fulltext.pdf)

(news 2021) RADIS now has a Development Plan draft. Have a look on our 💬 Slack [#roadmap](https://radis-radiation.slack.com/archives/C014RGS3Z6E)


---

# Developer Tips

### Git Workflow

- Have a look at the [Astropy Development Workflow](https://docs.astropy.org/en/latest/development/workflow/development_workflow.html#development-workflow). We should use something very similar here. 

### Refactor commits

- See the [EinsteinPy guide on how to refactor Commits](https://github.com/einsteinpy/einsteinpy/wiki/How-to-refactor-commits) 



---

# OpenAstronomy 

## Google Summer of Code

![](https://wiki.osgeo.org/images/5/50/GSoC2016Logo.jpg)

Radis participates in GSoC as part of the OpenAstronomy organization. 

* [GSoC Guidelines](https://openastronomy.org/gsoc/student_guidelines.html) - read this first and follow the instructions!

### 💡 Ideas for GSoC 2021

The RADIS team is currently writing some [💡 GSOC 2021 project proposals](https://github.com/radis/radis/issues?q=is%3Aissue+label%3A%F0%9F%92%A1gsoc2021). Some ideas :
- Optimize which Lineshape engine to use (LDM/historical) depending on the spectrum type : https://github.com/radis/radis-benchmark/issues/5
- GPU for nonequilibrium. See GPU Roadmap https://github.com/radis/radis/issues/144
- Automatic differentiation for tuning uncertain molecular data and/or computing exact Jacobian spectra. https://github.com/radis/radis/issues/153
- Performance: reduce Memory usage https://github.com/radis/radis/issues/118
- Read more line databases, in particular interface to ExoMol and ChiantiPy : https://github.com/radis/radis/issues/34  
- RADIS for Big Data : switch to lazy database librairies like Vaex, stream the database to spectra "on-the-fly" 

### GSoC 2020

* [GSoC 2020 Project Ideas](http://openastronomy.org/gsoc/gsoc2020) (then search for `radis` projects)

Proposals : 
* [GSOC-2020 Application-RADIS-Aditya Bharadwaj: (Atmospheric Interface to the RADIS Spectral Code)](https://github.com/radis/radis/wiki/GSOC-2020-Application-RADIS-Aditya-Bharadwaj:-(Atmospheric-Interface-to-the-RADIS-Spectral-Code))

* [GSOC 2020 Application RADIS Pankaj Mishra: Accelerate Synthetic Spectra Calculations](https://github.com/radis/radis/wiki/GSOC-2020-Application-RADIS-Pankaj-Mishra:-Accelerate-Synthetic-Spectra-Calculations)  [accepted ✔️] 