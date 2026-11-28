### Hi there 👋 I'm Thamil.

I have done PhD on the supercritical heat transfer characteristics under Prof. Sandip K Saha and Prof. Amit Agrawal at IIT Bombay.
My works involved improving turbulence modelling in accurately capturing heat transfer behaviour in different supercritical fluids, and optimizing the methods to mitigate or delay the deterioration phenomenon. I defended my thesis on November 19, 2026.

I love programming for,
- Postprocessing and Data Visualization
- Automating my workflows
- Works on ANSYS Fluent, Python, C, C++
- Fun!

## Currently Working on
- **_H5CFD_CLI_**: Building a CFD-Post replacement but as a CLI tool initially, for large scale automation of postprocessing, then build a GUI layer on top of it.
- **_journal_py_**: Building a journal file from ANSYS Fluent case file for easier automation of cases within supercritical CLI
- **_foamMeshToFluent3D_** and optimize it to run faster than in-built OpenFOAM converter
- parametric study in supercritical CLI for batching multiple cases.
- Learning to work on CHAPSim to run DNS on supercritical heat transfer.

## Previously Worked on
- Supercritical CLI migrated to OpenHPC Cluster from ROCKS.
- **_supercritical_CLI_**: Fully automated CLI based ANSYS Fluent Workflow for simulating supercritical heat transfer through pipe
    - Meshing done in OpenFOAM Blockmesh
    - Conversion to 2D by own-code base (foamToFluent2D)
    - Property journal generated for maximum accurate interpolation based on gradient descent
    - Job handling, monitoring, postprocessing and then report generation based on defined template in LATEX.
    - Conducts a mesh dependency test based on optimized set of parametersand generate a report.
- **_residual_HPC_**: Simultaneously monitor residuals for multiple ANSYS Fluent running in ROCKS HPC.
- **_post_CLI_**: Postprocessing CLI tool based on pyFluent that batch postprocesses all files inside a target folder based on a template settings from JSON
- **_foamToFluent2D_**: Mesh conversion tool for converting all structured 2.5D meshes in OpenFOAM into 2D meshes for ANSYS Fluent (polyMesh to .msh)

## Publications
- Murugan, T., Agrawal, A., & Saha, S. K., “Numerical Analysis of Pulsatile Flow of Supercritical Fluids Through a Vertical Pipe,” _Heat Transfer_, pp.1-16, October 2026, https://doi.org/10.1002/htj.70399.
- Murugan, T., Agrawal, A., & Saha, S. K., "Proposal of a turbulent Prandtl number model for predicting heat transfer deterioration in supercritical flows", _Physics of Fluids_, vol. 37, no. 9, September 2025, https://doi.org/10.1063/5.0284649.
- Murugan, T., Raj, A. K., Agrawal, A., & Saha, S. K., "Study on Convective Heat Transfer of Supercritical Water in Annular Square Channel", _Heat Transfer Engineering_, vol. 44, no. 20, pp. 1847–1863, 2023, https://doi.org/10.1080/01457632.2022.2162012.

\#Turbulence \#CFD \#Supercritical #Heat-transfer #Aerodynamics
