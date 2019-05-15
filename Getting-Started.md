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

### Dependencies

Grammaticus has dependency on com.google.guava(v26.0-jre) and icu4j 64 or higher. Please make sure you have access to public maven repository before building the source code.  If you use a later version of icu4j, you may have issues with the PluralRules test as the CLDR rules for pluralization are in that library.  

### Compile the source code only.

    $ mvn compile

Compiled class files are in target/.

### Build the jar.

    $ mvn package
    $ ls target/*.jar
      target/grammaticus-1.0.1-SNAPSHOT-sources.jar
      target/grammaticus-1.0.1-SNAPSHOT.jar


### Build the jar and install to locale m2 repository.

    $ mvn install -C

## Configure Grammaticus

Grammaticus use locale configure file to configure some default values. The configure file is located at, [src/main/java/com/force/i18n/grammaticus.properties](https://github.com/salesforce/grammaticus/blob/master/src/main/java/com/force/i18n/grammaticus.properties). Following is an example of grammaticus.properties. 

| Property      | Description   | Default value | 
| ------------- | ------------- | --------------
| rootLabelFile  | The entry of all the message files. If you are build a big project, it's better to separate messages into several files and import them into label.xml.  | label.xml |
| rootDictionaryFile | The entry of all the entities(nouns) and adjectives | names.xml |
| dictionaryFileNames | Canonical names of files that have dictionary entries instead of labels | names.xml,adjectives.xml |
| missingLabelPrefix | Missing label prefix appended when a referenced label is missing | __MISSING LABEL__\u0020 |
| logDuplicateLabels | Whether duplicated labels (same section/key in the label files) should be logged | false |
| cacheLabelSets | Whether to cache label sets in memory | true |
| cacheDir | Where to store the cache. | target/ncache |
| nonTranslatedSections | Contains a comma separated set of section names that are OK to not be translated. | UiSkin,LanguageName |
| failOnMissingDeclension | Should we fail on a language we don't understand, or should we roll with it? | true |