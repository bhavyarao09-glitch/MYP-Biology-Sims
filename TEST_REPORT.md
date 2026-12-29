# Verification report — 29 December 2026
## Automated checks
120 checks passed; zero failed across the newly generated standalones, original file byte comparisons and homepage links. Each lab's model was exercised over default values and every min/max corner combination. The inline JavaScript parsed successfully in Node.js. A lightweight DOM harness ran the actual inline page scripts for all 22 labs, checking trial logging, sweep graph execution, CSV-export handler and reset. It does not replace a real browser. The homepage has 22 distinct local lab targets and parsed JavaScript.

Science-oriented checks included direction reversal/equilibrium for osmosis and diffusion; limiting resources; enzyme activity optimum and saturation; hormone sequences; Mendelian limiting crosses; logistic approach to carrying capacity; coupled predator–prey time series; conservation and nonnegative stock in the lake model; all 18 catalase assessment values; and the potato mass direction at and either side of isotonicity.

Original integrity: 33 recovered files compared byte-for-byte with downloaded versions. 29 of 30 original HTML files passed inline-script syntax checks; the original cellular_systems_virtual_microscope.html had an incomplete conditional expression. The original is untouched and a separately repaired copy passed syntax check. External network assets and the working behaviour of the legacy files were not verified. Original educational models have not undergone comprehensive scientific validation.

## Not verified
A browser rendering test was attempted but Chromium's executable was missing. Visual rendering, responsive appearance and real download/keyboard mechanics are not verified. No GitHub deployment was performed. Models are intended for education; no empirical calibration or independent subject-matter sign-off was conducted.

## Detailed test log
PASS cell-explorer model default and min/max combinations
PASS cell-explorer script syntax and original links
PASS microscope model default and min/max combinations
PASS microscope script syntax and original links
PASS viruses model default and min/max combinations
PASS viruses script syntax and original links
PASS osmosis model default and min/max combinations
PASS osmosis script syntax and original links
PASS diffusion model default and min/max combinations
PASS diffusion script syntax and original links
PASS biomolecules model default and min/max combinations
PASS biomolecules script syntax and original links
PASS food-tests model default and min/max combinations
PASS food-tests script syntax and original links
PASS yeast model default and min/max combinations
PASS yeast script syntax and original links
PASS chloroplast model default and min/max combinations
PASS chloroplast script syntax and original links
PASS photosynthesis model default and min/max combinations
PASS photosynthesis script syntax and original links
PASS respiration model default and min/max combinations
PASS respiration script syntax and original links
PASS enzyme model default and min/max combinations
PASS enzyme script syntax and original links
PASS homeostasis model default and min/max combinations
PASS homeostasis script syntax and original links
PASS menstrual-cycle model default and min/max combinations
PASS menstrual-cycle script syntax and original links
PASS genetics model default and min/max combinations
PASS genetics script syntax and original links
PASS biotech model default and min/max combinations
PASS biotech script syntax and original links
PASS population model default and min/max combinations
PASS population script syntax and original links
PASS predator-prey model default and min/max combinations
PASS predator-prey script syntax and original links
PASS aral-sea model default and min/max combinations
PASS aral-sea script syntax and original links
PASS catalase model default and min/max combinations
PASS catalase script syntax and original links
PASS potato-osmosis model default and min/max combinations
PASS potato-osmosis script syntax and original links
PASS osmosis-pilot model default and min/max combinations
PASS osmosis-pilot script syntax and original links
PASS Cells: typical cell features
PASS Microscope: field diameter decreases with magnification
PASS Virus: genetic material but no independent metabolism
PASS Osmosis: sign, equilibrium and impermeability
PASS Diffusion: reversals and equality
PASS Food-test positive and negative controls
PASS Yeast: zero substrate/time and optimum trend
PASS Chloroplast: ordinary epidermis model zero
PASS Photosynthesis: zero limiting resource and saturation
PASS Respiration: aerobic component zero at zero oxygen
PASS Enzyme: temperature/pH optimum and substrate saturation
PASS Homeostasis: stronger feedback gives closer approach to set point
PASS Hormones: LH surge and later progesterone rise
PASS Inheritance: AA x aa all dominant; aa x aa none
PASS Biotech: no confounder vs +10 confounder
PASS Population: above/below K converges without forced K change
PASS Predator–prey: two nonnegative series, starting values correct
PASS Water budget: zero balance and conservation policy improves stock
PASS Catalase: exact 18 values from assessment
PASS Potato versions: positive/negative gradient and isotonic point
PASS cell-explorer DOM harness run, record, graph, CSV, reset
PASS microscope DOM harness run, record, graph, CSV, reset
PASS viruses DOM harness run, record, graph, CSV, reset
PASS osmosis DOM harness run, record, graph, CSV, reset
PASS diffusion DOM harness run, record, graph, CSV, reset
PASS biomolecules DOM harness run, record, graph, CSV, reset
PASS food-tests DOM harness run, record, graph, CSV, reset
PASS yeast DOM harness run, record, graph, CSV, reset
PASS chloroplast DOM harness run, record, graph, CSV, reset
PASS photosynthesis DOM harness run, record, graph, CSV, reset
PASS respiration DOM harness run, record, graph, CSV, reset
PASS enzyme DOM harness run, record, graph, CSV, reset
PASS homeostasis DOM harness run, record, graph, CSV, reset
PASS menstrual-cycle DOM harness run, record, graph, CSV, reset
PASS genetics DOM harness run, record, graph, CSV, reset
PASS biotech DOM harness run, record, graph, CSV, reset
PASS population DOM harness run, record, graph, CSV, reset
PASS predator-prey DOM harness run, record, graph, CSV, reset
PASS aral-sea DOM harness run, record, graph, CSV, reset
PASS catalase DOM harness run, record, graph, CSV, reset
PASS potato-osmosis DOM harness run, record, graph, CSV, reset
PASS osmosis-pilot DOM harness run, record, graph, CSV, reset
PASS Homepage contains 22 unique working relative lab links
PASS Original byte equality: BioSim_Studio_Website.zip
PASS Original byte equality: Corrected_Menstrual_Cycle_Hormone_Simulation(1).html
PASS Original byte equality: Corrected_Menstrual_Cycle_Hormone_Simulation.html
PASS Original byte equality: Enzyme_Activity_Simulator.html
PASS Original byte equality: Enzyme_Lab_Resources.zip
PASS Original byte equality: Enzyme_Simulator.html
PASS Original byte equality: MYP5_Biology_Virtual_Labs.html
PASS Original byte equality: Menstrual_Cycle_Simulation_with_Journal.html
PASS Original byte equality: acellular_virology_taxonomic_distinction_lab (1).html
PASS Original byte equality: are_viruses_alive_interactive_simulation.html
PASS Original byte equality: biology_hub_website.zip
PASS Original byte equality: biomolecules_interactive_simulation.html
PASS Original byte equality: blood_glucose_feedback_interactive.html
PASS Original byte equality: cell_explorer_lab_improved.html
PASS Original byte equality: cell_organelles_distinction_simulator.html
PASS Original byte equality: cellular_systems_virtual_microscope.html
PASS Original byte equality: from_data_to_decisions_interactive_simulation.html
PASS Original byte equality: from_data_to_decisions_interactive_simulation_fixed.html
PASS Original byte equality: index(1).html
PASS Original byte equality: index.html
PASS Original byte equality: interactive_microscope_workstation_fixed.html
PASS Original byte equality: osmosis_membrane_transport_accurate.html
PASS Original byte equality: osmosis_membrane_transport_simulation.html
PASS Original byte equality: osmosis_membrane_transport_tracer.html
PASS Original byte equality: physiological_homeostasis_simulator.html
PASS Original byte equality: physiological_homeostasis_simulator_with_journal.html
PASS Original byte equality: rheo_chloroplast_criterion_c_simulation(1).html
PASS Original byte equality: rheo_chloroplast_criterion_c_simulation.html
PASS Original byte equality: rhoeo_leaf_chloroplast_simulation_fixed.html
PASS Original byte equality: simplified_interactive_cell_explorer.html
PASS Original byte equality: virus_investigator_interactive_lab.html
PASS Original byte equality: virus_investigator_lab_MRS_GHREN.html
PASS Original byte equality: yeast_respiration_interactive_simulation.html
TOTAL 120 passed; 0 failed


InThinking branding update: all 22 standalone scripts unchanged; logo embedded using the original image bytes; navigation updated to repository-root library.html; all linked local HTML files verified. Browser rendering and deployment of this new revision not tested.
