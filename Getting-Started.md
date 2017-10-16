> Grammaticus is written in Java, managed by Maven.

## Get the source code

Source code is available for download at, [https://github.com/salesforce/grammaticus](https://github.com/salesforce/grammaticus).

    $ git clone git@github.com:salesforce/grammaticus.git
    Cloning into 'grammaticus'...
    remote: Counting objects: 463, done.
    remote: Total 463 (delta 0), reused 0 (delta 0), pack-reused 463
    Receiving objects: 100% (463/463), 2.69 MiB | 7.42 MiB/s, done.
    Resolving deltas: 100% (213/213), done.

    $ ls -g
    total 64
    -rw-r--r--   1 wheel   1.4K Sep  5 21:28 LICENSE.txt
    -rw-r--r--   1 wheel   4.3K Sep  5 21:28 README.md
    drwxr-xr-x   4 wheel   136B Sep  5 21:28 config/
    -rw-r--r--   1 wheel   7.3K Sep  5 21:59 pom.xml
    drwxr-xr-x   4 wheel   136B Sep  5 21:28 src/

* **config/** - Contains template files for DTD.
* **pom.xml** - Maven POM file.
* **src/** - Source code, including all tests.

## Build the code

> Note: Completing the build process requires running maven. Make sure that you have maven installed.

### Compile the source code only.

    $ maven compile

Compiled class files are in target/.

### Build the jar.

    $ maven package
    $ ls target/*.jar
      target/grammaticus-1.0.1-SNAPSHOT-sources.jar
      target/grammaticus-1.0.1-SNAPSHOT.jar


### Build the jar and install to locale m2 repository.

    maven install -C

## Configure Grammaticus

Grammaticus use locale configure file to configure some default values. The configure file is located at, src/main//java/com/force/i18n/grammaticus.properties. Following is an example of grammaticus.properties. 

    ##
    # Properties for the Grammaticus library
    # Stored in a resource bundle as it's the lowest common denominator of configuration in javaland
    #

    # If you want to override the language provider on startup, replace this with a class that
    # can be instantiates as a subclass of LanguageProvider
    #LanguageProvider=

    # The file that is the "root" label file that contains the reference to all of the other files to import
    rootLabelFile=labels.xml

    # The file that contains the nouns/adjectives for a given language
    rootDictionaryFile=names.xml

    # Canonical names of files that have dictionary entries instead of labels
    dictionaryFileNames=names.xml,adjectives.xml

    # Missing label prefix appended when a referenced label is missing
    missingLabelPrefix=__MISSING LABEL__\u0020

    # Whether duplicated labels (same section/key in the label files) should be logged
    logDuplicateLabels=false

    # Whether to cache label sets in memory; you really want this to be true.
    cacheLabelSets=true

    # Where to store the cache.
    cacheDir=target/ncache
    #
    # Contains a comma separated set of section names that are OK to not be translated.
    nonTranslatedSections=UiSkin,LanguageName

    # Should we fail on a language we don't understand, or should we roll with it?
    failOnMissingDeclension=true

