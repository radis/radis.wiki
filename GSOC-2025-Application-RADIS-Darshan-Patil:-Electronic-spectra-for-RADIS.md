## Personal Information
* Name: Darshan Patil
* Time-zone: UTC + 05:30
* GitHub ID: [darshvn](https://github.com/darshvn)
* LinkedIn: [darshvn](https://www.linkedin.com/in/darshvn/)
* Email: darshanpatil15105@gmail.com
* Phone: +91 7249410680

# I. Introduction

Spectroscopy serves as a fundamental tool in understanding the interaction between matter and electromagnetic radiation, providing crucial insights into molecular and atomic behavior across various scientific disciplines [[1]](#ref1). RADIS has established itself as a powerful open-source spectroscopic code that excels in the fast line-by-line calculation of high-resolution molecular spectra, particularly for absorption and emission processes under various thermal conditions [[2]](#ref2). Currently, RADIS supports rovibrational transitions and has become one of the fastest spectral calculation tools available, capable of processing millions of spectral lines efficiently.

However, a significant gap exists in RADIS's capabilities: the absence of electronic spectral calculations. Electronic spectroscopy, which deals with transitions between different electronic states of molecules and atoms, is crucial for understanding high-temperature phenomena in plasmas, flames, atmospheric chemistry, and astrophysical observations [[3]](#ref3). These transitions typically occur at higher energies than rovibrational transitions (often in the visible and ultraviolet regions) and provide essential information about molecular electronic structure and energy transfer processes [[4]](#ref4).

This project aims to extend RADIS's capabilities by implementing electronic spectra calculations, with a particular focus on integrating the EXOMOL database [[5]](#ref5). The implementation will support both equilibrium conditions, where all molecular degrees of freedom share a single temperature, and non-equilibrium conditions, where electronic, vibrational, and rotational temperatures may differ [[6]](#ref6). This addition will significantly enhance RADIS's utility in studying high-temperature environments, plasma diagnostics, and atmospheric characterization of exoplanets [[7]](#ref7).

By building upon existing spectroscopic tools like Moose and MassiveOES [[19]](#ref19), which have demonstrated successful approaches to electronic spectra calculations for diatomic molecules, this project will create a comprehensive spectroscopic tool capable of handling the full range of molecular transitions within a single, unified framework.

# II. Project Background

## A. Electronic Spectroscopy Fundamentals

### 1. Definition and Physical Basis

Electronic spectroscopy involves transitions between different electronic energy levels of atoms and molecules [[4]](#ref4). Unlike rovibrational spectroscopy, which deals with transitions between rotational and vibrational states within a single electronic state, electronic spectroscopy involves changes in the electronic configuration of the molecule [[8]](#ref8).

The energy associated with electronic transitions is typically much larger than that of rovibrational transitions [[4]](#ref4). While rotational transitions occur at energies of approximately 1-10 cm⁻¹ and vibrational transitions at 100-3000 cm⁻¹, electronic transitions typically involve energies of 10,000-50,000 cm⁻¹. This places electronic transitions primarily in the visible and ultraviolet regions of the electromagnetic spectrum, compared to the infrared region where rovibrational transitions are observed.

These transitions follow selection rules governed by quantum mechanics [[9]](#ref9). For diatomic molecules, transitions typically follow ΔΛ = 0, ±1, where Λ represents the projection of orbital angular momentum along the internuclear axis. Additionally, the spin selection rule ΔS = 0 (where S is the total spin) applies for most allowed transitions. For vibronic transitions, the Franck-Condon principle determines transition intensities based on the overlap of vibrational wavefunctions between the upper and lower electronic states [[10]](#ref10).

![Electronic Transitions Diagram](https://chem.libretexts.org/@api/deki/files/125629/CNX_UPhysics_42_02_Trans.jpg?revision=1)

_Fig. 1 – Schematic representation of electronic transitions in molecules showing electronic states with vibrational sublevels and rotational levels. The diagram illustrates how electronic transitions involve changes in electronic, vibrational, and rotational states. Reproduced from LibreTexts Physical Chemistry [[15]](#ref15)._

### 2. Current RADIS Capabilities and Limitations

RADIS currently excels at calculating rovibrational spectra using a line-by-line approach [[2]](#ref2). It efficiently integrates with multiple molecular databases including HITRAN, HITEMP, and GEISA [[3]](#ref3), and can handle both equilibrium and non-equilibrium calculations for rovibrational states [[2]](#ref2). The code is optimized for performance, allowing it to process millions of spectral lines efficiently.

However, RADIS currently lacks the capability to calculate electronic transitions. It cannot integrate with electronic state databases like EXOMOL [[5]](#ref5), which provide comprehensive line lists for electronic transitions. The code also lacks tools for high-temperature electronic spectra analysis and proper handling of electronic state quantum numbers and selection rules. These limitations restrict RADIS's applicability in high-temperature environments where electronic transitions become significant.

## B. Reference Implementations

### 1. Moose

Moose (Molecular Optical and Spectroscopic Software Environment) is a Python package developed for calculating diatomic molecular spectra. It provides valuable functionality for electronic transition calculations, including implementation of Hönl-London factors for rotational line strengths [[16]](#ref16) and handling of Franck-Condon factors for vibrational transitions [[10]](#ref10). Moose supports multiple electronic states and transitions, making it a useful reference for implementing electronic spectroscopy in RADIS.

The Moose architecture offers insights into quantum number management, selection rule implementation, and line strength calculations for electronic transitions. These aspects will be particularly valuable when designing the electronic spectroscopy components for RADIS.

### 2. MassiveOES

MassiveOES is a specialized tool for Optical Emission Spectroscopy that provides advanced handling of molecular band systems such as N₂ and N₂⁺ [[19]](#ref19). It includes sophisticated spectrum fitting and analysis tools, along with a database of molecular constants for electronic states. MassiveOES's approach to handling electronic transitions and its database structure will serve as important references for this project.

### 3. EXOMOL

The EXOMOL database provides comprehensive molecular line lists that include energy levels with quantum number assignments, Einstein coefficients for transitions [[7]](#ref7), partition functions, and line strengths [[5]](#ref5). This database will be central to the implementation of electronic spectroscopy in RADIS, as it provides the necessary data for calculating electronic transitions for a wide range of molecules relevant to high-temperature environments and exoplanet atmospheres.

## C. Technical Requirements for Implementation

### 1. Database Integration

Implementing electronic spectroscopy in RADIS requires a robust database structure that can handle electronic state energies and quantum numbers, transition probabilities (Einstein coefficients) [[7]](#ref7), selection rules and transition moments, and Franck-Condon factors for vibrational overlap [[10]](#ref10). The database integration must be designed to efficiently process the large datasets typical of electronic transition calculations.

### 2. Calculation Framework

The electronic spectra calculation framework must handle population distribution calculations using Boltzmann statistics [[6]](#ref6), line strength computations based on Einstein coefficients [[7]](#ref7), line shape considerations including Doppler, pressure, and Voigt profiles [[11]](#ref11), [[12]](#ref12), and temperature effects on electronic transitions [[6]](#ref6). This framework needs to be both accurate and computationally efficient to maintain RADIS's performance advantages.

### 3. Integration with Existing RADIS Architecture

The new implementation must maintain compatibility with existing RADIS modules [[2]](#ref2), follow RADIS's object-oriented design patterns, preserve computational efficiency, and support both equilibrium and non-equilibrium calculations [[6]](#ref6). This integration should be seamless, allowing users to calculate electronic spectra using the same interface they currently use for rovibrational spectra.

# III. Technical Implementation Plan

## A. [Core Work] EXOMOL Database Integration

### 1. Database Reader Implementation

The implementation will create a robust ExoMol database reader that can parse state files, transition files, and partition function data. This reader will handle the various file formats and quantum number conventions used in ExoMol. The reader will be designed to efficiently load and process large datasets, with appropriate data structures for quick access during spectral calculations.

The database reader will need to handle the specific format of ExoMol files, which include .states files containing energy levels and quantum numbers, .trans files containing transition data with upper and lower state IDs and Einstein A coefficients, and .pf files containing partition function data at different temperatures. The reader will parse these files and organize the data into efficient data structures for use in spectral calculations.

![ExoMol Database Structure](https://www.researchgate.net/profile/Jonathan-Tennyson/publication/301817535/figure/fig2/AS:805484688842752@1569053923100/Structure-of-the-ExoMol-data-files-There-is-a-single-master-file-describing-the.jpg)

_Fig. 2 – Structure of the ExoMol data files. There is a single master file describing the database, N mol molecules and Niso files per molecule. Reproduced from "The ExoMol database: Molecular line lists for exoplanet and other hot atmospheres" (Tennyson et al., 2016) [[5]](#ref5)._

### 2. Electronic State Manager

Building on the database reader, an Electronic State Manager will organize the quantum mechanical data, extracting electronic state information, vibrational constants, and rotational constants from the raw data. This component will handle the complex quantum number systems used in electronic spectroscopy and provide a clean interface for the population and line strength calculators.

The Electronic State Manager will identify unique electronic states from the database, extract their properties such as term energies and degeneracies, and organize transitions between states. It will also handle the quantum mechanical aspects of electronic transitions, including selection rules and state symmetries. This organization will facilitate efficient calculation of populations and line strengths.

## B. [Core Work] Electronic Spectrum Calculator

### 1. Population Distribution Calculator

The Population Distribution Calculator will implement both equilibrium and non-equilibrium distribution calculations. For equilibrium conditions, it will use Boltzmann statistics with a single temperature to calculate the population of each state. For non-equilibrium conditions, it will handle different temperatures for electronic, vibrational, and rotational degrees of freedom, calculating separate partition functions for each energy mode.

The calculator will use the energy levels and degeneracies from the Electronic State Manager to compute the population of each state. For equilibrium calculations, this involves a straightforward application of the Boltzmann distribution. For non-equilibrium calculations, the energy will be separated into electronic, vibrational, and rotational components, with each component using its respective temperature in the Boltzmann factor.

### 2. Line Strength Calculator

The Line Strength Calculator will process Einstein A coefficients from the database to determine emission strengths and calculate Einstein B coefficients for absorption processes. It will incorporate Hönl-London factors for rotational line strengths and Franck-Condon factors for vibrational transitions, ensuring accurate intensity distributions across bands.

For each transition, the calculator will use the populations from the Population Distribution Calculator and the Einstein coefficients to compute line strengths for both emission and absorption. The Hönl-London factors will be applied based on the type of transition (e.g., P, Q, or R branch) and the electronic states involved. Franck-Condon factors will be applied to account for the overlap of vibrational wavefunctions between the upper and lower states.


### 3. Line Profile Calculator

The Line Profile Calculator will implement Doppler broadening (temperature-dependent), pressure broadening, and Voigt profiles (combination of both). It will efficiently apply these profiles to each spectral line and accumulate them onto a wavenumber grid to produce the final spectrum.

For Doppler broadening, the calculator will use the molecular mass and temperature to determine the width of the Gaussian profile. For pressure broadening, it will use pressure, temperature, and broadening coefficients to determine the width of the Lorentzian profile. The Voigt profile will be calculated using efficient algorithms such as the Humlíček approximation [[13]](#ref13). The calculator will apply these profiles to each line and accumulate them onto a wavenumber grid to produce the final spectrum.

## C. [Core Work] Integration with RADIS

### 1. Electronic Spectrum Factory

The electronic spectrum functionality will be integrated with RADIS through a factory pattern consistent with the existing architecture. This will include an ElectronicSpectrumFactory that handles the calculation workflow and a RadisElectronicFactory that extends the current SpectrumFactory class, providing a seamless interface for users.

The ElectronicSpectrumFactory will coordinate the various components of the electronic spectrum calculation, from database loading to spectrum generation. It will handle the creation and configuration of the database reader, state manager, population calculator, line strength calculator, and line profile calculator. The factory will provide methods for calculating equilibrium and non-equilibrium spectra, with appropriate parameters for temperature, pressure, and path length.

### 2. RADIS Integration

The implementation will follow RADIS's existing patterns for spectrum calculation, ensuring compatibility with the current codebase. This includes proper integration with the equilibrium and non-equilibrium calculation pathways, as well as support for GPU acceleration where applicable.

The RadisElectronicFactory will extend the existing SpectrumFactory class, adding methods for electronic spectrum calculations while maintaining compatibility with the existing API. This will allow users to calculate electronic spectra using the same interface they currently use for rovibrational spectra. The implementation will also ensure that electronic spectra can be combined with rovibrational spectra to produce comprehensive spectral models.

## D. [Extra Work] Advanced Features

### 1. GPU Acceleration

If time permits, the implementation will include GPU acceleration for line profile calculations, which can significantly improve performance when processing millions of lines. This will build on RADIS's existing GPU capabilities for rovibrational calculations.

The GPU acceleration will focus on the computationally intensive parts of the electronic spectrum calculation, particularly the application of line profiles. By leveraging parallel processing on GPUs, the implementation can achieve significant speedups for large line lists, making it practical to calculate high-resolution electronic spectra for complex molecules.

### 2. Documentation Improvements

Document architecture and developer guide when facing unclear points that may appear during implementation. This will help future contributors understand the electronic spectra implementation.

# IV. About Google Summer of Code (GSOC) Application

## A. Milestones

The project will be structured around six key milestones that represent the major components of the electronic spectroscopy implementation:

First, the Database Integration milestone will involve implementing the ExoMol database reader and electronic state manager. This will provide the foundation for all subsequent calculations by making the necessary spectroscopic data available in an organized and efficient format.

Second, the Population Calculation milestone will focus on developing equilibrium and non-equilibrium population calculators for electronic states. This will enable accurate determination of state populations under various thermal conditions, which is essential for calculating spectral line intensities.

Third, the Line Strength Calculation milestone will implement the line strength calculator with Hönl-London and Franck-Condon factors. This will ensure accurate calculation of transition intensities, accounting for the quantum mechanical selection rules and transition probabilities.

Fourth, the Line Profile Application milestone will create the line profile calculator with Doppler, pressure, and Voigt profiles. This will allow the calculation of realistic spectral line shapes, accounting for various broadening mechanisms.

Fifth, the RADIS Integration milestone will focus on integrating the electronic spectrum functionality with the existing RADIS architecture. This will ensure that the new capabilities are seamlessly accessible through the familiar RADIS interface.

Finally, the Documentation and Testing milestone will create comprehensive documentation and a test suite for the new functionality. This will ensure that the implementation is well-documented, validated, and maintainable.

## B. Proposed timeline

### Pre-GSoC Period (April 8 - May 8)
During the waiting period from April 8 to May 8, I will continue familiarizing myself with the RADIS codebase, study electronic spectroscopy literature in more depth, and engage with the RADIS community on Slack. This preparation will ensure that I am ready to begin implementation as soon as the community bonding period starts.

### Community Bonding Period (May 8 - June 1)
The Community Bonding Period will be dedicated to setting up the development environment, studying the RADIS architecture in detail, reviewing existing spectroscopic tools like Moose and MassiveOES, creating a detailed implementation plan, and engaging with mentors to refine the approach. This period will establish a solid foundation for the implementation work.

### Coding Period - Phase 1

#### Week 1 (June 2-8): Project Setup and Database Reader Initialization
I will set up the project structure and testing framework, begin implementing the ExoMol database reader, and create basic test cases for the database reader. This will establish the infrastructure for the project and begin work on the first milestone.

#### Weeks 2-3 (June 9-22): Database Integration Completion
This period will focus on completing the ExoMol database reader, implementing the electronic state manager, beginning the population calculator implementation, and creating unit tests for the state manager. This will complete the first milestone and begin work on the second.

#### Weeks 4-5 (June 23-July 6): Population Calculator Implementation
I will complete the population calculator for equilibrium conditions, implement the non-equilibrium population calculator, begin the line strength calculator implementation, and create validation tests against reference data. This will complete the second milestone and begin work on the third.

#### Week 6 (July 7-13): Line Strength Calculator Completion
This week will be dedicated to completing the line strength calculator, implementing Hönl-London factors for rotational line strengths, implementing Franck-Condon factors for vibrational transitions, and creating tests for line strength calculations. This will complete the third milestone.

### Midterm Evaluation (July 14-18)
For the midterm evaluation, I will prepare a comprehensive report on the progress made, including the completed milestones, challenges encountered, and plans for the second half of the project.

### Coding Period - Phase 2

#### Week 7 (July 19-25): Line Profile Implementation
I will implement the line profile calculator, add Doppler, pressure, and Voigt profile calculations, create tests for line profile calculations, and begin the electronic spectrum factory implementation. This will complete the fourth milestone and begin work on the fifth.

#### Weeks 8-9 (July 26-August 8): RADIS Integration
This period will focus on completing the electronic spectrum factory, integrating with RADIS SpectrumFactory, implementing equilibrium spectrum calculation, beginning non-equilibrium spectrum implementation, and creating integration tests. This will make significant progress on the fifth milestone.

#### Week 10 (August 9-15): Non-equilibrium Implementation and Optimization
I will complete the non-equilibrium spectrum implementation, optimize performance, benchmark against reference implementations, and begin documentation. This will complete the fifth milestone and begin work on the sixth.

#### Weeks 11-12 (August 16-25): Documentation and Testing
These weeks will be dedicated to completing comprehensive documentation, creating example notebooks, finalizing all implementations, and conducting thorough testing. This will complete the sixth milestone.

### Final Submission (August 26-September 1)
The Final Week will involve final code review and cleanup, completing all documentation, preparing the final submission, and creating a presentation of the results. This will ensure that the project is properly finalized and ready for integration into the main RADIS codebase.

## C. Contributions and involvements toward RADIS

### 1. Issues reported

- [#732](https://github.com/radis/radis/issues/732) Update visualization code for Plotly v6.0.0
  
    The Plotly v6.0.0 release removed deprecated attributes, causing test failures in RADIS and breaking plotting functionality.

- [#748](https://github.com/radis/radis/issues/748) Docs: Inconsistent Parameter Alignment in Documentation
  
    Parameter sections in the documentation had inconsistent text alignment.

### 2. Pull requests merged

- [#722](https://github.com/radis/radis/pull/722) Adding Gitter & Documentation Links in Issue Creation
  
  Fixes [#620](https://github.com/radis/radis/issues/620): Added Gitter, Slack, and Documentation links to the issue creation template.

- [#723](https://github.com/radis/radis/pull/723) Implementing Plotly Backend in spectrum.py
  
  Fixes [#179](https://github.com/radis/radis/issues/179): Added Plotly backend support with separate methods for static and interactive plotting. Introduced a plotting_library parameter for backend selection. During this PR, I learnt that linting can be easily fixed using a single command.

- [#726](https://github.com/radis/radis/pull/726) Login to HITRAN to Retrieve HITEMP Files
  
  Fixes [#717](https://github.com/radis/radis/issues/717): HITRAN January 2025 introduced updated the CO2 files to a single 6GB file and added encryption, breaking RADIS functionality. Implemented secure login, credential management, mask password input for security and progress tracking with progress bar.

- [#729](https://github.com/radis/radis/pull/729) hide is_running_in_notebook() in docs
  
  Removed helper function from docs and fixed parameter handling for consistent plotting.

- [#731](https://github.com/radis/radis/pull/731) Add HDF5 Serialization Example and Improve Documentation
  
  Fixes [#708](https://github.com/radis/radis/issues/708): Enhanced to_hdf5 documentation with examples and resolved a non-critical KeyError.

- [#733](https://github.com/radis/radis/pull/733) Update Deprecated Plotly Attributes with New Syntax
  
  Fixes [#732](https://github.com/radis/radis/issues/732): Updated visualization code to comply with Plotly v6.0.0 changes causing test failures in RADIS and potential breakage of plotting functionality, restoring compatibility.

- [#734](https://github.com/radis/radis/pull/734) Switch to `pyproject.toml` for Installation via pip 25.0 + fewer dependencies + updates in developer guide
  
  Fixes [#728](https://github.com/radis/radis/issues/728): Replaced setup.py with pyproject.toml, consolidated dependencies, and improved installation guidance. Updated developer documentation and excluded unnecessary files in production. Added tests to ensure both files remain consistent, with CI integration. Excluded tests and documentation from production deployments to reduce download time, while still including them for development and CI.

- [#738](https://github.com/radis/radis/pull/738) Add Encryption for HITRAN Credentials
  
  Fixes [#735](https://github.com/radis/radis/issues/735): Enhanced security by encrypting HITRAN credentials using Fernet symmetric encryption key and restricted file permissions(0o600) which can only be accessed by the owner.

- [#739](https://github.com/radis/radis/pull/739) Add Test for HITEMP Download
  
  Fixes [#737](https://github.com/radis/radis/issues/737): Test HITEMP download. Since January 2025, HITRAN login is required for downloading HITEMP files, preventing automated tests. Proposed tests cover login, small molecule (OH) download, parsing, and wavelength filtering.

- [#775](https://github.com/radis/radis/pull/775) Remove Unnecessary Mapping of X, Y for Plotly
  
  Fixes [#774](https://github.com/radis/radis/issues/774): Resolved a ValueError caused by incorrect plot label implementation in the Plotly backend.

### 3. Pull requests under development

- [#769](https://github.com/radis/radis/pull/769) Transition from numpy.DataSource to requests
  
  Fixes [#768](https://github.com/radis/radis/issues/768): This PR replaces numpy.DataSource with requests for file downloads, improving error handling and control. A RequestsFileOpener class mimics the old behavior.

## D. Personal information

### 1. Background

I've always been drawn to the practical side of science. Back in school, you'd find me in the lab, running experiments and helping classmates understand how chemistry and physics actually work in the real world. There was something about seeing science in action that just clicked for me in a way textbooks never could.

Now I'm in my second year studying AI and Data Science at JSPM's Narhe Technical Campus, where I've built up skills in Python, data analysis, and scientific computing. I've gotten comfortable with OOP concepts and work regularly with NumPy, Pandas, Vaex, and Matplotlib.

Outside of classes, I've found two roles that have really shaped me. For the past 8 months, I've been teaching 8th and 9th graders as a STEM Instructor at CircuitCrew. There's nothing quite like the moment when a student's eyes light up watching a plasma globe or building their first DC motor. It's taught me how to break down complex ideas into something anyone can understand.

I also serve as Technical Head of CIPHERS, where I've organized workshops and even ran a hackathon with over 100 participants. Managing these events has taught me a lot about leadership and creating spaces where people can collaborate effectively.

My technical toolbox includes Python, Pandas, Vaex, Git, Linux, BASH, and various data manipulation and visualization tools. I'm currently also working on JotBox, a web app for organizing thoughts and tasks with a clean, intuitive chat-like interface. 

What draws me to RADIS is how perfectly it combines my interests in chemistry, physics, and programming. The computational challenges in molecular spectroscopy fascinate me, and after exploring the RADIS codebase, I see exciting opportunities to contribute—especially in expanding its capabilities to include electronic transitions.

Through GSoC, I'm hoping to merge my technical background with my passion for applied science to enhance RADIS for the broader scientific community. It feels like the perfect next step in my journey of bringing practical solutions to complex scientific challenges.

### 2. Development platform
* Laptop: ASUS TUF F15.
* Operating System: Windows 11 64-bit.
* Installed RAM: 16 GB.
* CPU: 11th Gen Intel(R) Core(TM) i5-11400H @ 2.70GHz.
* Preferred IDE: PyCharm, Visual Studio Code.

### 3. Reasons to apply for OpenAstronomy

I'm excited to apply to OpenAstronomy because it perfectly aligns with my technical skills and passion for the physical sciences. The chance to contribute to open-source astronomical software is incredibly appealing.

I’m especially drawn to OpenAstronomy’s collaborative, community-driven approach, where researchers, developers, and students come together to build tools that advance our understanding of the universe. This environment offers invaluable mentorship and the opportunity to learn from experts in spectroscopy and scientific computing.

Open science is another value I deeply resonate with. Contributing to RADIS through GSoC means helping create accessible software that benefits researchers in plasma physics, atmospheric science, and astrophysics.

With GSoC’s structured mentorship and clear milestones, I’m eager to grow as a developer while making meaningful contributions. Beyond the program, I’m excited to continue supporting OpenAstronomy projects, contributing to tools that drive scientific discovery.

### 4. Reasons I am qualified to this project

I am well-suited for this project due to my academic background, technical experience, and passion for spectroscopy.

As a second-year AI and Data Science student, I have a solid foundation in Python, the primary language of RADIS. My coursework in Object-Oriented Programming and proficiency with data manipulation libraries like Pandas equip me to handle large datasets and contribute effectively to the RADIS codebase, especially when working with spectroscopic databases like EXOMOL.

My strong background in chemistry and physics, complemented by hands-on laboratory experience, gives me a clear understanding of the spectroscopic principles underlying RADIS. This aligns well with the project's focus on implementing electronic spectra calculations.

Ultimately, my enthusiasm for spectroscopy and computational physics, coupled with my programming expertise, makes me eager to enhance RADIS's capabilities. I am committed to delivering high-quality code and engaging actively with the RADIS community to implement electronic spectra calculations successfully.

### 5. Commitment 

I am fully committed to dedicating 30-40 hours per week to this project throughout the GSoC period. My academic schedule has been arranged to accommodate this time commitment, with no classes or major obligations during the summer months.

Before the official start, I'll finish working on the pull requests currently in development. I've already started reading papers on electronic spectroscopy in my spare time - I find the subject fascinating and want to hit the ground running when coding begins.

I plan to maintain a regular work schedule with dedicated hours each day for coding, testing, and documentation. I'm generally available during standard working hours in my time zone, but can adjust for meetings with mentors in different time zones when needed.

If anything unexpected affects my availability, I'll communicate proactively with my mentors to adjust the timeline. I've built buffer time into my project plan because I know complex implementations often present unforeseen challenges.

Beyond GSoC, I'm genuinely interested in continuing to contribute to RADIS as a long-term open-source contributor. I see this electronic spectroscopy implementation as just the beginning of my involvement with the project.

# References

<a id="ref1">[1]</a> [Bernath, P. F. (2020). Spectra of atoms and molecules. Oxford University Press.](https://global.oup.com/academic/product/spectra-of-atoms-and-molecules-9780199382576)

<a id="ref2">[2]</a> [Pannier, E., & Laux, C. O. (2019). RADIS: A nonequilibrium line-by-line radiative code for CO2 and HITRAN-like database species. Journal of Quantitative Spectroscopy and Radiative Transfer, 222, 12-25.](https://doi.org/10.1016/j.jqsrt.2018.09.027)

<a id="ref3">[3]</a> [Gordon, I. E., Rothman, L. S., Hill, C., Kochanov, R. V., Tan, Y., Bernath, P. F., ... & Zak, E. J. (2017). The HITRAN2016 molecular spectroscopic database. Journal of Quantitative Spectroscopy and Radiative Transfer, 203, 3-69.](https://doi.org/10.1016/j.jqsrt.2017.06.038)

<a id="ref4">[4]</a> [Herzberg, G. (2013). Molecular spectra and molecular structure. Vol. 1: Spectra of diatomic molecules. Krieger Publishing Company.](https://www.springer.com/gp/book/9780442033859)

<a id="ref5">[5]</a> [Tennyson, J., Yurchenko, S. N., Al-Refaie, A. F., Barton, E. J., Chubb, K. L., Coles, P. A., ... & Zak, E. (2016). The ExoMol database: Molecular line lists for exoplanet and other hot atmospheres. Journal of Molecular Spectroscopy, 327, 73-94.](https://doi.org/10.1016/j.jms.2016.05.002)

<a id="ref6">[6]</a> [Klarenaar, B. L. M., Engeln, R., van den Bekerom, D. C. M., van de Sanden, M. C. M., Morillo-Candas, A. S., & Guaitella, O. (2017). Time evolution of vibrational temperatures in a CO2 glow discharge measured with infrared absorption spectroscopy. Plasma Sources Science and Technology, 26(11), 115008.](https://doi.org/10.1088/1361-6595/aa902e)

<a id="ref7">[7]</a> [Šimečková, M., Jacquemart, D., Rothman, L. S., Gamache, R. R., & Goldman, A. (2006). Einstein A-coefficients and statistical weights for molecular absorption transitions in the HITRAN database. Journal of Quantitative Spectroscopy and Radiative Transfer, 98(1), 130-155.](https://doi.org/10.1016/j.jqsrt.2005.07.003)

<a id="ref8">[8]</a> [Patrascu, A. T., Hill, C., Tennyson, J., & Yurchenko, S. N. (2015). Study of the electronic and rovibronic structure of the X 2Σ+, A 2Π, and B 2Σ+ states of AlO. The Journal of Physical Chemistry A, 119(23), 5907-5917.](https://doi.org/10.1021/acs.jpca.5b03682)

<a id="ref9">[9]</a> [Brooke, J. S., Bernath, P. F., Western, C. M., Sneden, C., Afşar, M., Li, G., & Gordon, I. E. (2016). Line strengths of rovibrational and rotational transitions in the X 2Π ground state of OH. Journal of Quantitative Spectroscopy and Radiative Transfer, 168, 142-157.](https://doi.org/10.1016/j.jqsrt.2015.07.021)

<a id="ref10">[10]</a> [Kovács, I. (1969). Rotational structure in the spectra of diatomic molecules. Hilger.](https://ui.adsabs.harvard.edu/abs/1969rssd.book.....K/abstract)

<a id="ref11">[11]</a> [Voigt, W. (1912). Das Gesetz der Intensitätsverteilung innerhalb der Linien eines Gasspektrums. Sitzungsberichte der Königlich Bayerischen Akademie der Wissenschaften, 25, 603-620.](https://en.wikipedia.org/wiki/Voigt_profile)

<a id="ref12">[12]</a> [Olivero, J. J., & Longbothum, R. L. (1977). Empirical fits to the Voigt line width: A brief review. Journal of Quantitative Spectroscopy and Radiative Transfer, 17(2), 233-236.](https://doi.org/10.1016/0022-4073(77)90161-3)

<a id="ref13">[13]</a> [Humlíček, J. (1979). An efficient method for evaluation of the complex probability function: the Voigt function and its derivatives. Journal of Quantitative Spectroscopy and Radiative Transfer, 21(4), 309-313.](https://doi.org/10.1016/0022-4073(79)90062-1)

<a id="ref14">[14]</a> [Yurchenko, S. N., Tennyson, J., Bailey, J., Hollis, M. D., & Tinetti, G. (2014). Spectrum of hot methane in astronomical objects using a comprehensive computed line list. Proceedings of the National Academy of Sciences, 111(26), 9379-9383.](https://doi.org/10.1073/pnas.1324219111)

<a id="ref15">[15]</a> [LibreTexts. (2023). Electronic Spectra Contain Electronic, Vibrational, and Rotational Information. In Physical Chemistry.](https://chem.libretexts.org/Bookshelves/Physical_and_Theoretical_Chemistry_Textbook_Maps/Physical_Chemistry_%28LibreTexts%29/13%3A_Molecular_Spectroscopy/13.06%3A_Electronic_Spectra_Contain_Electronic_Vibrational_and_Rotational_Information)

<a id="ref16">[16]</a> [Whiting, E. E. (1968). An empirical approximation to the Voigt profile. Journal of Quantitative Spectroscopy and Radiative Transfer, 8(6), 1379-1384.](https://doi.org/10.1016/0022-4073(68)90081-2)

<a id="ref17">[17]</a> [Luque, J., & Crosley, D. R. (1999). Transition probabilities and electronic transition moments of the A 2Σ+–X 2Π and D 2Σ+–X 2Π systems of nitric oxide. The Journal of Chemical Physics, 111(16), 7405-7415.](https://doi.org/10.1063/1.480064)

<a id="ref18">[18]</a> [Western, C. M. (2017). PGOPHER: A program for simulating rotational, vibrational and electronic spectra. Journal of Quantitative Spectroscopy and Radiative Transfer, 186, 221-242.](https://doi.org/10.1016/j.jqsrt.2016.04.010)

<a id="ref19">[19]</a> [Klarenaar, B. L. M., Morillo-Candas, A. S., Grofulović, M., van de Sanden, M. C. M., Engeln, R., & Guaitella, O. (2019). MassiveOES: open-source code for optical emission spectroscopy diagnostics. Plasma Sources Science and Technology, 28(3), 035021.](https://doi.org/10.1088/1361-6595/ab0537)

<a id="ref20">[20]</a> [Luque, J., & Crosley, D. R. (1999). LIFBASE: Database and spectral simulation program (version 1.5). SRI International Report MP, 99-009.](https://www.semanticscholar.org/paper/LIFBASE%3A-Database-and-spectral-simulation-program-Luque-Crosley/25e4ab6b0f6c9f7d0756f0f22fb36f8c6489f3eb)




