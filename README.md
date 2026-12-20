# Data Analysis w/ CERN Open Data
This is a very informal selection of jupyter notebooks which utilise CERN Open Data to 
sharpen my data analysis skills and deepen my understanding of particle physics.

These notebooks are very informal; they are not a scientific report or anything, just a chance for me
to play around with some particle physics. I am certain there must be inefficiencies or errors pervasive 
through my code and physics, so feel free to let me know if you spot an error -- I am just a student after all!

CERN Open Data is available [here](https://opendata.cern.ch) if you would like to have a look yourself!

(Note, all the units are natural, so it appears that momentum, mass, energy etc. all have units of 
eV, but this is only because we have artificially set c=1)

### File Breakdown
#### CalculatingHiggsMassFromLeptonDecays.ipynb
This was my first experience using CERN Open Data, and so is void of any consideration of uncertainties.
This project uses three events where a Higgs Boson decays into four leptons
to calculate the mass of the Higgs, by using measurements of the lepton energy and momentum.

#### LeptonIdentifier.ipynb
Uses the same dataset as the previous notebook, and uses similar techniques to identify the specific
leptons present in the decay from the higgs particle.