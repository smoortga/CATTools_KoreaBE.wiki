### 2018 recipe, CMSSW 10_2_X

(still uses slc6 architecture)
```
SCRAM_ARCH=slc6_amd64_gcc700; export SCRAM_ARCH
cmsrel CMSSW_10_2_20
cd CMSSW_10_2_20/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git cms-addpkg RecoMET/METFilters
git clone git@github.com:cms-egamma/EgammaPostRecoTools.git  EgammaUser/EgammaPostRecoTools
cd  EgammaUser/EgammaPostRecoTools
git checkout master
cd -
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-data/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
git clone https://github.com/smoortga/CATTools_KoreaBE.git CATTools_KoreaBE
cd CATTools_KoreaBE
git checkout master
git submodule init
git submodule update
cd CommonTools/scripts
git remote add for_cat https://github.com/minerva1993/hep-tools.git
git remote update
git checkout -t for_cat/cat_stable

cd ../../..
scram b -j10
cd CATTools_KoreaBE/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V10_3 -i mcsamples.txt -s
./submitCrab3.py -n V10_3 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).

### V10_3

```
scram project -n V10_2 CMSSW_10_2_20
cd V10_3/src
cmsenv
git cms-addpkg PhysicsTools/PatAlgos
git cms-addpkg RecoMET/METFilters
git clone git@github.com:cms-egamma/EgammaPostRecoTools.git  EgammaUser/EgammaPostRecoTools
cd  EgammaUser/EgammaPostRecoTools
git checkout master
cd -
git cms-addpkg EgammaAnalysis/ElectronTools
rm EgammaAnalysis/ElectronTools/data -rf
git clone git@github.com:cms-data/EgammaAnalysis-ElectronTools.git EgammaAnalysis/ElectronTools/data
git clone https://github.com/smoortga/CATTools_KoreaBE.git CATTools_KoreaBE
cd CATTools_KoreaBE
git checkout master
git submodule init
git submodule update
cd CommonTools/scripts
git remote add for_cat https://github.com/minerva1993/hep-tools.git
git remote update
git checkout -t for_cat/cat_stable

cd ../../..
scram b -j10
cd CATTools_KoreaBE/CatProducer/prod
cmsRun PAT2CAT_cfg.py
```
**For production**
```
./submitCrab3.py -n V10_3 -i mcsamples.txt -s
./submitCrab3.py -n V10_3 -i datasamples.txt -s
```
Don't forget to apply different GT for RunA~C (ReReco) and RunD (PromptReco).


