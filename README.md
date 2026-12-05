# jupyter-nb-NVD-CVE
NVD and CVE visualization with MyBinder.org

Available Live at:
[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/IndependentChatbot/jupyter-nb-NVD-CVE/main)

## Testing with Data

> For testing purposes, a mirror of data is used in the analysis [CVEProject](https://github.com/CVEProject)

```bash
git -v
ls -al
cat .bashrc 
ls -al ./data
git clone --no-checkout --depth=1 https://github.com/CVEProject/cvelistV5.git
ls -al ./cvelistV5/
cd cvelistV5/
git sparse-checkout init --cone
git sparse-checkout set cves/2026
git checkout main
cd ..
git checkout main
ls -al
find cves -type f -name 'CVE-*.json' | wc -l
cd cves/
ls -al
find ./2026 -type f -name 'CVE-*.json' | wc -l
git clean -fdx
git gc --prune=now
find ./2026 -type f -name 'CVE-*.json' | wc -l -c

#careful, lots of data to process!
#find ./2026 -type f -name 'CVE-*.json' -exec wc -l -c {} +
```

References:

1. CVEProject. *Github*. 2026. [cve-schema](https://github.com/CVEProject/cve-schema/blob/main/schema/CVE_Record_Format.json) Last accessed: Dec 5, 2026.

2. R. Byers, C. Turner, T. Brewer. National Vulnerability Database, National Institute of Standards and Technology. 2022. (https://doi.org/10.18434/M3436)
