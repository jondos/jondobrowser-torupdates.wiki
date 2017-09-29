Welcome to the **jondobrowser-torupdates** wiki!  

# About this project  
**jondobrowser-torupdates** is based on [torupdates](https://github.com/lancerajee/torupdates).  
**jondobrowser-torupdates** is used to maintain update service for **JonDoBrowser**.  
It is currently installed in [JonDoBrowser update server](https://jondobrowser.jondos.de/).  

# Dependencies  
Please refer to [README.md](https://github.com/jondos/jondobrowser-torupdates#dependencies)  
You may need to install additional packages.  
```
sudo apt-get install libio-captureoutput-perl libparallel-forkmanager-perl libxml-libxml-perm libjson-perl
```

# Patching  
## branding change  
```bash
git grep -l 'TorBrowser' | xargs sed -i 's/TorBrowser/JonDoBrowser/g'
git grep -l 'torbrowser' | xargs sed -i 's/torbrowser/jondobrowser/g'
sed -i -- 's#tor-browser#jondobrowser#g' ./update_responses
```
## config.yml  
archive_url, bundles_url, mars_url -> https://jondobrowser.jondos.de/jondobrowser  
'alpha', 'release' fields inside channels section must be updated to latest version number. (currently 7.5a1)  
In 'version' section, change browser version and platform version to latest ones respectively. (7.5a1 and 52.2.0)  
'incremental_from' fields can contain previous version numbers. (e.g., 7.0a3)  

## update_responses  
In 'extract_martools' sub, find `my $marzip = "$FindBin::Bin...";` and replace with the following line.
```bash
my $marzip = "$FindBin::Bin/mar-tools/mar-tools-$osname.zip";
```

## gen_incrementals  
Duplicate update_responses and rename it to gen_incrementals.  
Or make it point to update_responses.

## kaitian.gpg
This file is contained in [jondobrowser-build](https://github.com/jondos/jondobrowser-build) project. (Except for master branch)  
Just copy this file into the root directory of this repository.  

# Usage  
When a new version of JonDoBrowser is available, follow these steps to push them to update service.  
1. (build server) Compile JonDoBrowser with [jondobrowser-build](https://github.com/jondos/jondobrowser-build).  
(If you are already running a download server, you can skip to step 4).
2. (download server) Clone **jondobrowser-torupdates** to `/var/www/`.  
3. (download server) Rename directory. `mv jondobrowser-torupdates torupdates`.  
4. (from build server to download server) Copy the directory that contains new version of JonDoBrowser packages (`/path/to/jondobrowser-build/alpha/unsigned/7.5a1/`) and paste it in `htdocs/jondobrowser/`.  
5. (download server) Run `./gen_incrementals`.  
6. (Mac server codesign and gpg sign) Run `./codesign-jondo` with optional parameter `--codesign-mac` for codesigning .dmg files.  
[codesign-jondo project](https://github.com/jondos/jondobrowser-misc/tree/master/codesign-jondo)  
7. (Ubuntu server for signing mar) Run `./sign-mar` with primary/secondary key.  
[sign-mar project](https://github.com/jondos/jondobrowser-misc/tree/master/sign-mar)  
8. (download server) Update `/var/www/torupdates/htdocs/blog/RecommendedVersions` with the latest version.
9. (download server) Run `./update_responses`.  
10. (download server) Run `./create_release_links --from-version [new_version] --to-directory current --basedir /var/www/torupdates/htdocs/releases`