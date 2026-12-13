# Branches

We have two main branches on GitHub:

* [`development`](https://github.com/Macaulay2/M2/tree/development) -- all pull requests are merged into this branch
* [`stable`](https://github.com/Macaulay2/M2/tree/stable) -- most recent stable release

The `development` branch will always be ahead of the `stable` branch, so any merges are done by fast-fowarding.

Near release time we have a release branch, with name of the form `release-X.Y-branch`, which is occasionally rebased onto `development`.

# Version numbers

The convention for version numbers of Macaulay2 is this:

* **1.YY.MM**: a major release, such as occurs every 6 months (May 15 and November 15), stable, made into binary distributions
* **1.YY.MM.1**: a minor update, with changes people might want, stable, suitable minor updates to binary distributions on certain architectures
* **1.MM.YY-n-gxxxxxxxxxx**:  a development version, with no binary distributions.  The version number is obtained using `git describe --tags --dirty`.

# Release procedure

* Things to do when incrementing the version number to X.Y.Z, say :
   - increment the version number in the file [`VERSION`](https://github.com/Macaulay2/M2/blob/stable/M2/VERSION)
   - increment the version number and add an entry to [`M2/BUILD/rpm/Macaulay2.spec`](https://github.com/Macaulay2/M2/blob/stable/M2/BUILD/rpm/Macaulay2.spec)
   - commit the two files and push upstream

* Things to do when developing a binary release for version X.Y (or version X.Y.Z)
  - make a git branch of the form `release-X.Y-branch` and switch to it

        git checkout -b release-X.Y-branch
  - push it upstream:

        git push -u origin release-X.Y-branch

  - open a draft pull request
  
  - run `npm install` in `M2/Macaulay2/packages/Style` to make sure that our vendored copy of KaTeX is up to date.

  - update the file [`M2/Macaulay2/packages/Macaulay2Doc/changes.m2`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/packages/Macaulay2Doc/changes.m2) to take the release into account

    - find out how the file [`Macaulay2/m2/exports.m2`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/m2/exports.m2) has changed since the previous release (using `git diff`), and make appropriate entries to document the new symbols and the deleted symbols.

    - find out how the file [`Macaulay2/packages/=distributed-packages`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/packages/=distributed-packages) has changed since the previous release, and make appropriate entries to document the new packages.  See [`Macaulay2/packages/Macaulay2Doc/README`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/packages/Macaulay2Doc/README) for helper code.

    - find out which packages have been featured in articles published by the *Journal of Software for Algebra and Geometry* at https://msp.org/jsag/ since the previous release, and add certification blocks to those packages, using the template in the file [`Macaulay2/packages/CertificationTemplate`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/packages/CertificationTemplate).  The git commit number in the certification should point to a version of the package that is identical with the version provided by the journal.  (If necessary, add commits and merge them in to provide one.)  Also, make appropriate entries to document the newly published and certified packages.
  - periodically rebase the branch onto the `development` branch.  Continue accepting pull requests into the `development` branch.
  - After no more PR's that will add new symbols (e.g., new exported functions in *Core*, new packages) will be merged, build the branch locally and update the grammars:
    + Prism (syntax highlighting in html documentation) - https://github.com/d-torrance/prismjs-macaulay2
      - `PATH="/path/to/builddir/M2:$PATH" npm run update` to update symbols
      - Update `CHANGELOG.md` and bump the version number in `package.json` (and `package-lock.json`).
      - Tag the release, push to GitHub, and run `npm publish`
      - In the M2 repo, go to `M2/Macaulay2/packages/Style` and update the version of `prismjs-macaulay2` in `package.json`.
      - Run `npm install` and `npm run build`.
      - Commit the new `prism.js` that was generated to the release branch.
    + Emacs - https://github.com/Macaulay2/M2-emacs
      - Copy the generated files from `Macaulay2/editors/emacs` (in your build directory) to the `M2-emacs` repo.
      - Bump the version number in each of the .el files to match the upcoming M2 release
      - Push to GitHub
      - Update the M2-emacs submodule commit on the release branch
* When the release is ready, do:
  -  on the branch `release-X.Y-branch`, do:

         git tag release-X.Y
         git push origin release-X.Y

  - mark the pull request as ready and merge it into `development`
  - push the release tag to the `stable` branch:
   
         git push origin release-X.Y:stable

  - pushing the release tag runs the [Build distribution tarballs](https://github.com/Macaulay2/M2/actions/workflows/make-dist.yml) workflow (it can also be run by hand).  Download its `dist-tarballs` artifact and upload:
    - `Macaulay2-X.Y.tar.gz` to the [source code](https://macaulay2.com/Downloads/SourceCode/) page on the website and to the [GitHub releases](https://github.com/Macaulay2/M2/releases) page
    - `Macaulay2-docs-X.Y.tar.gz` to the [other source code](https://macaulay2.com/Downloads/OtherSourceCode/) page on the website
  - on the web site, update the documentation and version number
  - add the new version number to the [`versions.json`](https://macaulay2.com/doc/versions.json) file on the website.  This is a file that should exist on the webserver in the same directory as the various `Macaulay2-X.Y` subdirectories containing the documentation.  It should contain a JSON object whose elements are key-value pairs corresponding to all of the Macaulay2 versions that have documentation available on the website in decreasing order.  The keys contain how each version will appear in the dropdown version selection menu, and the values contain the corresponding version numbers, e.g.,
    ```js
    {"latest release (1.22)": "1.22", "1.21": "1.21", "1.20": "1.20"}`
    ```
     This is used by [`version-select.js`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/packages/Style/version-select.js) in the `Style` package to create the dropdown menu.

# Checking new releases and distributions

There are some things about a new distribution of Macaulay2 that should be checked manually.  Install the distribution on your system as the ultimate user will and then try:

- **emacs M2 interaction**: Press <kbd>f12</kbd> and verify that Macaulay2 starts.

- **emacs M2 mode**: Visit the file `/tmp/foo.m2` and verify that the buffer is in Macaulay2 mode.

- **emacs Macaulay2 info documentation**: Start the emacs Info documentation reader with <kbd>C</kbd>-<kbd>h</kbd> <kbd>i</kbd> and verify that menu items are present in the node	`(dir)Top` for the various Macaulay2 packages in a section entitled "Macaulay2 and its packages".

- **readline**:  Start M2 in a terminal window and then type the following characters: <kbd>r</kbd><kbd>e</kbd><kbd>s</kbd><kbd>o</kbd><kbd>TAB</kbd>.  The partial word should be completed to `resolution`.  Then press <kbd>C</kbd>-<kbd>a</kbd>. # Verify that the cursor is now at the beginning of the line.

- uncategorized packages should get a keyword:
  ```m2
  select(separate_" " version#"packages", p -> (readPackage p)#Keywords === {"Uncategorized"})
  ```

- check existing keywords for sensibility and near duplicates
  ```m2
  stack sort unique flatten apply(separate_" " version#"packages", p -> (readPackage p)#Keywords)
  ```

- `DebuggingMode` should be turned off in packages:
  ```m2
  select(separate_" " version#"packages", p -> (readPackage p)#DebuggingMode)
  ```

- See whether the documentation looks okay.  Do this both without and with installing a fresh copy of `FirstPackage` and restarting.  Make sure the example output is there.
  ```m2

		i1 : loadPackage "FirstPackage"

		o1 = FirstPackage

		o1 : Package

		i2 : help firstFunction

		o2 = firstFunction
		     *************

		     Description
		     ===========

		     Here we show an example.

		     +--------------------+
		     |i1 : firstFunction 1|
		     |                    |
		     |o1 = Hello World!   |
		     +--------------------+
		     |i2 : firstFunction 0|
		     |                    |
		     |o2 = D'oh!          |
		     +--------------------+

		     Ways to use firstFunction :
		     ===========================

		       * "firstFunction(ZZ)" -- a silly first function

		o2 : DIV
  ```

* see whether <kbd>C</kbd>-<kbd>c</kbd> works in emacs and in a terminal, both for M2 and its subjobs:
  ```m2
		i1 : while true do 1
		  C-c C-cstdio:1:15:(3): error: interrupted

		i12 : run "sleep 10"
		  C-c C-c			<-- interrupted immediately -->
		o12 = 2				<-- right answer

		i2 : run "sleep 10"
		  C-c C-c			<-- too much delay -->
		o2 = 0				<-- wrong answer


		i3 : uninstallPackage "Schubert2"; installPackage "Schubert2"
			...
						<-- wait for it to start running examples:
		--making example results for Riemann-Roch on a curve in file /Users/dan/Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Schubert2/example-output/___Riemann-__Roch_spon_spa_spcurve.out
		ulimit -t 700; ulimit -s 8192; cd /var/folders/40/dy88l5qd361391m_3v2m51bm0000gn/T/M2-69452-0/9-rundir/; /Users/dan/src/M2/github/Macaulay2-M2-clone/M2/BUILD/dan/builds.tmp/mac64.production/M2 --silent --print-width 77 --stop --int --no-readline -q -e 'loadPackage("Schubert2", Reload => true, FileName => "/Users/dan/src/M2/github/Macaulay2-M2-clone/M2/Macaulay2/packages/Schubert2.m2")' <"/var/folders/40/dy88l5qd361391m_3v2m51bm0000gn/T/M2-69452-0/4___Riemann-__Roch_spon_spa_spcurve.m2" >>"/Users/dan/Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Schubert2/example-output/___Riemann-__Roch_spon_spa_spcurve.errors" 2>&1
		  C-c C-c			<-- then interrupt it:
		  				<-- expect it to stop immediately with something like this:
		/Users/dan/Library/Application Support/Macaulay2/local/share/doc/Macaulay2/Schubert2/example-output/___Riemann-__Roch_spon_spa_spcurve.errors:0:1: (output file) error: Macaulay2 exited with return code 2
		/var/folders/40/dy88l5qd361391m_3v2m51bm0000gn/T/M2-69452-0/4___Riemann-__Roch_spon_spa_spcurve.m2:0:1: (input file)
		stdio:4:1:(3): error: subprocess interrupted
  ```

* see whether the `--int` command line option works to suppress `SIGINT` handling:
  ```m2
 		   <-- see whether you can interrupt M2 while it's waiting for input:

		   $ M2 --stop --int
		   i1 : C-c C-c
		   $ echo $?
		   130				<-- right answer

 		   <-- see whether you can interrupt M2 while it's running:

		   $ M2 --stop --int -e 'print hi ; while true do 1'
		     				<-- wait for "hi" to be printed
		   C-c C-c			<-- interrupted immediately -->
		   $ echo $?
		   130				<-- right answer
   ```

* see [`0-final-check-interactive-input-behaviour`](https://github.com/Macaulay2/M2/blob/stable/bugs/dan/0-final-check-interactive-input-behaviour) if changes have been made to top level user interaction

* see whether you can interrupt the printing out the following commands, e.g., in emacs with <kbd>C</kbd>-<kbd>c> <kbd>C</kbd>-<kbd>c</kbd>:
  ```m2
  << 1..50000
  1..50000
  ```

* run a benchmark and compare to previous versions to make sure optimization is on:
  ```m2
  benchmark "scan(0..10000,i->i^3)"
  loadPackage "Benchmark"
  runBenchmarks
  ```

* fix bugs

* add test files

* run `ldd M2` or `otool -L M2` in `...your-build-tree.../StagingArea/x86_64-MacOS-10.5/bin/` to see that we don't depend on any of our own sharable libraries (yet), or on any libraries installed in nonstandard locations, such as in `/sw/lib`

* do the same in `...your-build-tree.../StagingArea/x86_64-MacOS-10.5/libexec/Macaulay2/x86_64-MacOS-10.5/` for all the programs we compile and distribute

* check that readline and history and name completion work in an xterm

* look at html documentation 

* look at info documentation

* run M2 without `-q` option and then try `viewHelp` to see if the list of installed packages is up to date

* check for bad links:

		cd  ~/Library/Application\ Support/Macaulay2
			or
		cd ~/.Macaulay2
			and
		find . -name \*.html |xargs html-check-links

* try `viewHelp res`, etc.

* update [`Macaulay2/man/M2.1.in`](https://github.com/Macaulay2/M2/blob/stable/M2/Macaulay2/man/M2.1.in)

* check that alarm works or devise an automated test:
  ```m2

		i11 : alarm 4 ; for i from 0 do j = i
		stdio:10:31:(3): error: alarm occurred

		i13 : j

		o13 = 1858410
  ```

* check that `installPackage` works for the user (now, with no symbolic links) and that it creates a documentation database and finds and uses it, e.g.:
  ```m2
	      	i1 : installPackage "Classic"

		   and then:

		i1 : notify=true

		o1 = true

		i2 : loadPackage ("Classic",Reload=>true)
		--opened database: /Users/dan/src/M2/trunk/BUILD/dan/builds.tmp/mac64.production/StagingArea/x86_64-MacOS-10.6/lib/Macaulay2/x86_64-MacOS-10.6/Classic/cache/rawdocumentation-dcba-8.db
		--beginDocumentation: using documentation database, skipping the rest of /Users/dan/Library/Application Support/Macaulay2/local/share/Macaulay2/Classic.m2
		--package "Classic" loaded
		--loaded /Users/dan/Library/Application Support/Macaulay2/local/share/Macaulay2/Classic.m2

		o2 = Classic
  ```
* check that `installPackage "Macaulay2Doc"` works

* try `edit(dim,Module)`, in emacs under X and in emacs in an xterm

* verify that `applicationDirectory()` yields `~/Library/Application Support/Macaulay2/` under Mac OS X and `~/.Macaulay2` under other OSes.  Then verify that if that directory is removed, M2 can still start up (without the `-q` command line option).

* verify that `~/.Macaulay2/README` or `~/Library/Application Support/Macaulay2/README`, if it is deleted, is restored by running M2 without the `-q` option

* run <kbd>M</kbd>-<kbd>x</kbd> `Info-validate` on the info file

* make sure the links in the html documentation work

* run `make -k check` and check the output

* make sure the macos x readme file is up to date

* test SCSCP:
  - Start a server in one M2 process
    ```m2
		 i1 : loadPackage "SCSCP";
		 i2 : startServer();
		 [SCSCP][Server] Listening on :26133
    ```
  - Test the server from another M2 process by computing 1+2 and getting 3 in response:
    ```m2
		 i1 : loadPackage "SCSCP";
		 i2 : s = newConnection "localhost"
		 o2 = SCSCP Connection to Macaulay2 (0.1) on localhost:26133
		 i3 : s <== openMath 1+2
		 o3 = 3
    ```
  - Try to stop the server by typing a Ctrl-C on the first process
    ```m2
		 [SCSCP][Server] Listening on :26133
		 [SCSCP][Server] Incoming connection. Forking.
		   C-c C-c
		   currentString:1:16:(3):[15]: error: before eval: --backtrace update-- 
    ```
* Occasionally test all the packages that cache their example output.  This can be done on a machine where you have installed all the prerequisite external programs for those packages (see `../../M2/INSTALL`, "Rerunning the package examples"), with a fresh build tree, by adding the command line option RerunExamples=true to the `make` command.  If you forgot to do that the first time around, you can first clean the packages with `make clean-packages` in the `M2/Macaulay2/packages` directory of the build tree.
* Ensure that aborting works (see [#1099](https://github.com/Macaulay2/M2/issues/1099), [#4145](https://github.com/Macaulay2/M2/pull/4145)):
  ```m2
  i1 : debug Core; spin 1000000
   ^C^C
   Exit (y=yes/n=no/a=abort/b=backtrace)? a
   returning to top level

   i3 : 
   ```
  

# Post-Release Checklist

- Grammars (Prism and Emacs were already updated before the release; see above). Run each command with the new M2 on your `PATH`. Where one repo depends on another, update them in the order listed.
  - [language-macaulay2](https://github.com/Macaulay2/language-macaulay2/), the TextMate grammars, used for Macaulay2 syntax highlighting on GitHub (Linguist) and by vscode-macaulay2
    - `npm run update` updates the grammars; push to `master`, since vscode-macaulay2 and Linguist fetch from it
  - [highlightjs-macaulay2](https://github.com/d-torrance/highlightjs-macaulay2), used by reveal.js and by vscode-macaulay2's markdown previews
    - `make update` updates the symbols; then release it on npm
  - [vscode-macaulay2](https://github.com/Macaulay2/vscode-macaulay2), the VS Code extension for Macaulay2
    - depends on language-macaulay2, highlightjs-macaulay2, and prismjs-macaulay2
    - `npm run update-grammar` fetches the TextMate grammars from language-macaulay2's `master`
    - bump `highlightjs-macaulay2` and `prismjs-macaulay2` in `package.json`
    - `npm run update` updates the autocompletion symbols
  - [lezer-macaulay2](https://github.com/d-torrance/lezer-macaulay2), the Lezer grammar, used by codemirror-lang-macaulay2
    - `npm run update` updates the symbols and the operator precedence table; then release it on npm
  - [codemirror-lang-macaulay2](https://github.com/d-torrance/codemirror-lang-macaulay2), used by jupyterlab-macaulay2
    - depends on lezer-macaulay2
    - bump `lezer-macaulay2` in `package.json`; `npm run update` updates the autocompletion symbols; then release it on npm
  - [jupyterlab-macaulay2](https://github.com/d-torrance/jupyterlab-macaulay2), used by the Jupyter kernel
    - depends on codemirror-lang-macaulay2
    - bump `codemirror-lang-macaulay2` in `package.json` (and `yarn.lock`, with `jlpm install`)
    - release with the [Jupyter Releaser](https://jupyter-releaser.readthedocs.io/) workflows (see `RELEASE.md`): in the Actions tab, run "Step 1: Prep Release" with the new version, check the draft release and its changelog, then run "Step 2: Publish Release", which publishes to PyPI and npm.
  - [Macaulay2-Jupyter-Kernel](https://github.com/Macaulay2/Macaulay2-Jupyter-Kernel)
    - `M2 --script generate-symbols.m2` updates the autocompletion symbols in `m2_kernel/symbols.py`
  - [pygments](https://github.com/pygments/pygments) (open a PR), used by the Jupyter kernel and minted
    - copy `Macaulay2/editors/pygments/macaulay2.py` from your build directory to `pygments/lexers/macaulay2.py`
  - [Macaulay2Web](https://github.com/pzinn/Macaulay2Web)
    - depends on prismjs-macaulay2; bump it in `package.json`
    - `npm run update-symbols` updates the autocompletion symbols
  - [macaulay2.nvim](https://github.com/Macaulean/macaulay2.nvim)
    - `M2 --script syntax/update-symbols.m2`
- Binary distributions:
  - [Homebrew](https://github.com/Macaulay2/homebrew-tap)
    - In `Formula/macaulay2.rb`, update `url` and `sha256` to the new release tag and delete the `revision` line, if any.
    - GitHub's tarball of the tag doesn't include the submodules, so update the commits in the `git_clone_at_commit` calls to match the release. In the M2 repo, list them with:

          git ls-tree release-X.Y M2/Macaulay2/editors/emacs M2/submodules/memtailor M2/submodules/mathic M2/submodules/mathicgb

    - Check whether the dependencies and patches need updating.
    - Open a pull request. CI builds the bottles; once it's green, apply the `pr-pull` label to publish them. Don't merge the pull request; `brew pr-pull` pushes the commits itself. (See [Updating a formula](https://github.com/Macaulay2/homebrew-tap/wiki/Updating-a-formula).)
    - Once the new `macaulay2` bottles are published, update `Formula/macaulay2-common.rb` to point at one of them in a second pull request (see [Updating `macaulay2-common`](https://github.com/Macaulay2/homebrew-tap/wiki/Bottling-M2#updating-macaulay2-common)).
  - [Debian](https://tracker.debian.org/pkg/macaulay2)
    - Prepare the packaging on [Salsa](https://salsa.debian.org/math-team/macaulay2) in the `debian/latest` branch and upload it to unstable.
    - Backport it to the supported Debian releases (stable and oldstable, and oldoldstable if it hasn't reached end of life). Usually this just means adding a changelog entry with the right `~bpoN+1` version suffix. Push each one to Salsa in the branch for its release (e.g., `debian/trixie`).
    - Run the [Build Debian packages](https://github.com/Macaulay2/M2/actions/workflows/build-deb.yml) workflow.
    - Run [`Repositories/upload-debs.sh`](https://github.com/Macaulay2/Macaulay2-web-site/blob/new-master/Repositories/upload-debs.sh) in the website repo to upload the packages from the workflow to the [apt repository](https://macaulay2.com/Repositories/Debian/) on the website. See the comments at the top of the script for details.
  - [Ubuntu PPA](https://launchpad.net/~macaulay2/+archive/ubuntu/macaulay2)
    - There are two recipes on Launchpad: [macaulay2-stable-noble](https://code.launchpad.net/~profzoom/+recipe/macaulay2-stable-noble), which builds the `debian/latest` branch, and [macaulay2-stable-bionic](https://code.launchpad.net/~profzoom/+recipe/macaulay2-stable-bionic), which builds the `ppa/bionic-stable` branch. The older Ubuntu releases need more backporting work, so `ppa/bionic-stable` has to be updated separately.
    - The recipes build from [a copy](https://code.launchpad.net/~profzoom/macaulay2/+git/ppa) of the Salsa repository that syncs every few hours. Push any changes to Salsa, then request an import on Launchpad rather than waiting.
    - Update the M2-emacs commit in the `nest emacs` line of each recipe to match the release (`git ls-tree release-X.Y M2/Macaulay2/editors/emacs`).
    - Request builds.
  - Fedora and RHEL
    - The [official Fedora package](https://packages.fedoraproject.org/pkgs/Macaulay2/Macaulay2/index.html) is maintained within Fedora, so there's nothing to do for it.
    - The [Build RPM packages](https://github.com/Macaulay2/M2/actions/workflows/build-rpm.yml) workflow runs when the release tag is pushed (or run it by hand if that fails) and builds packages for Fedora and RHEL-compatible distributions.
    - Run [`Repositories/upload-rpms.sh`](https://github.com/Macaulay2/Macaulay2-web-site/blob/new-master/Repositories/upload-rpms.sh) in the website repo to upload the packages from the workflow to the dnf repositories on the website ([Fedora](https://macaulay2.com/Repositories/Fedora/) and [RHEL](https://macaulay2.com/Repositories/Scientific/)). See the comments at the top of the script for details.
  - [Spack](https://packages.spack.io/package.html?name=macaulay2)
    - Open a pull request on [spack-packages](https://github.com/spack/spack-packages) adding the new version to `repos/spack_repo/builtin/packages/macaulay2/package.py`. It uses the source tarball from the website, so do this after that has been uploaded (see above).
    - [macaulay2-spack-packages](https://github.com/d-torrance/macaulay2-spack-packages) is used as a testing ground for changes before they go to spack-packages.
  - Arch
    - The [AUR package](https://aur.archlinux.org/packages/macaulay2) is maintained outside the M2 team, so there's nothing to do for it.
  - Nix
    - The [nixpkgs package](https://github.com/NixOS/nixpkgs/blob/master/pkgs/by-name/ma/macaulay2/package.nix) is maintained outside the M2 team, so there's nothing to do for it.
- Once the Debian packages are on the website, run the [Build and push testbot Docker image](https://github.com/Macaulay2/M2/actions/workflows/docker-testbot.yml) workflow to update the [testbot container](https://github.com/Macaulay2/M2/tree/stable/M2/BUILD/docker/testbot), which is used in workshop repositories. It installs Macaulay2 from the website's apt repository.