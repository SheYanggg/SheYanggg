# Yang She

**[Academic homepage](https://sheyanggg.github.io/)** · [Publications](https://sheyanggg.github.io/publications.html) · [Google Scholar](https://scholar.google.com/citations?user=sxteG-IAAAAJ&hl=en)

I’m a Ph.D. candidate in Materials Science and Engineering at Beijing Institute of Technology. I study how a moving welding arc heats metal and shapes the joint it leaves behind. My work combines finite-element simulation, physics-informed machine learning, and welding experiments.

## Selected projects

<table>
  <tr>
    <td width="43%" align="center" valign="middle">
      <a href="https://raw.githubusercontent.com/SheYanggg/SheYanggg/main/figures/cooling-fields.jpg"><img src="https://raw.githubusercontent.com/SheYanggg/SheYanggg/main/figures/cooling-fields.jpg" width="360" alt="Three columns show the FEM reference, PINN prediction and absolute error for top-surface temperature at 26, 40 and 120 seconds."></a>
      <p><sub>Top-surface cooling at 26, 40 and 120 s.</sub></p>
    </td>
    <td width="57%" valign="middle">
      <h3><a href="https://sheyanggg.github.io/projects.html#thermal-modeling">Predicting temperature during metal deposition</a></h3>
      <p><em>Doctoral research</em></p>
      <p>I built physics-informed models in PyTorch to predict how a deposited track heats and cools. The figure compares my cooling predictions with the finite-element reference at the same three times.</p>
      <p><strong><a href="https://sheyanggg.github.io/projects.html#thermal-modeling">Project overview</a></strong></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="43%" align="center" valign="middle">
      <a href="https://ars.els-cdn.com/content/image/1-s2.0-S0167577X26003320-gr2_lrg.jpg"><img src="https://raw.githubusercontent.com/SheYanggg/SheYanggg/main/figures/magnetic-welds.jpg" width="360" alt="Weld cross-sections and measurements for three magnetic field directions at four field strengths, with 2 mm scale bars."></a>
      <p><sub>Weld cross-sections. She et al., <em>Materials Letters</em> (2026), Fig. 2.</sub></p>
    </td>
    <td width="57%" valign="middle">
      <h3><a href="https://sheyanggg.github.io/projects.html#magnetic-welding">Steering the welding arc with a magnetic field</a></h3>
      <p><em>First author · Study design</em></p>
      <p>I designed an experiment to test how a magnetic field steers the arc in TIG welding. Changing the field direction shifted the weld bead and changed the grain size at the fusion line.</p>
      <p><strong><a href="https://sheyanggg.github.io/projects.html#magnetic-welding">Project overview</a> · <a href="https://doi.org/10.1016/j.matlet.2026.140372">Paper</a></strong></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="43%" align="center" valign="middle">
      <a href="https://ars.els-cdn.com/content/image/1-s2.0-S0888327026008538-gr7_lrg.jpg"><img src="https://raw.githubusercontent.com/SheYanggg/SheYanggg/main/figures/mbgn-architecture.jpg" width="360" alt="The MBGN network has separate branches for current and voltage signals and for molten-pool images, followed by feature fusion and a classifier."></a>
      <p><sub>MBGN architecture. Zhao et al., <em>Mechanical Systems and Signal Processing</em> (2026), Fig. 7.</sub></p>
    </td>
    <td width="57%" valign="middle">
      <h3><a href="https://sheyanggg.github.io/projects.html#defect-detection">Detecting defects during welding</a></h3>
      <p><em>Second author · Software</em></p>
      <p>I contributed software to combine electrical waveforms with images of the molten pool. On held-out weld data, the model reached a macro-F1 of 0.719.</p>
      <p><strong><a href="https://sheyanggg.github.io/projects.html#defect-detection">Project overview</a> · <a href="https://doi.org/10.1016/j.ymssp.2026.114696">Paper</a></strong></p>
    </td>
  </tr>
</table>

<table>
  <tr>
    <td width="43%" align="center" valign="middle">
      <a href="https://ars.els-cdn.com/content/image/1-s2.0-S3117415926000513-gr8_lrg.jpg"><img src="https://raw.githubusercontent.com/SheYanggg/SheYanggg/main/figures/solver-scaling.jpg" width="360" alt="Runtime against CPU core count for six solver and preconditioner combinations, measured at 1, 2, 4, 8 and 16 cores."></a>
      <p><sub>Runtime for six configurations. Xie et al., <em>China Welding</em> (2026), Fig. 8. <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a>.</sub></p>
    </td>
    <td width="57%" valign="middle">
      <h3><a href="https://sheyanggg.github.io/projects.html#parallel-simulation">Benchmarking solvers for welding heat flow</a></h3>
      <p><em>Co-author · Solver benchmarking</em></p>
      <p>I helped benchmark 17 solver and preconditioner combinations in FEniCSx and PETSc. The curves show how six of those configurations scaled from 1 to 16 CPU cores.</p>
      <p><strong><a href="https://sheyanggg.github.io/projects.html#parallel-simulation">Project overview</a> · <a href="https://doi.org/10.1016/j.cwe.2026.100070">Solver benchmark paper</a> · <a href="https://doi.org/10.1088/1742-6596/3277/1/012099">Multicore scaling paper</a></strong></p>
    </td>
  </tr>
</table>
