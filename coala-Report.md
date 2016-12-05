# Initial findings

https://travis-ci.org/yukiisbored/processing/builds/181062529

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | coalaBear, FilenameBear, InvalidLinkBear
| .c    | ClangComplexityBear, GNUIndentBear, CSecurityBear
| .h    | ClangComplexityBear, GNUIndentBear, CSecurityBear, CPPCheckBear, CPPCleanBear
| .yml  | YAMLLintBear, LineLengthBear
| .m    | ClangBear, LineLengthBear, ClangFunctionDifferenceBear, ClangASTPrintBear, ClangComplexityBear, ClangCloneDetectionBear, MatlabIndentationBear
| .md   | MarkdownBear, LineLengthBear
| .html | BootLintBear, HTMLLintBear, LineLengthBear
| .py   | PEP8Bear
| .java | CheckstyleBear

Which file types are not supported? none

Which file types had errors? Every file types as mentioned above

## Errors

```
core/build.xml
|  44| ••••<mkdir•dir="bin"•/>
|  45| ••••<javac•source="1.8"
|  46| »   •••target="1.8"
|  47| »   •••encoding="UTF-8"
|  48| »   •••includeAntRuntime="false"
|  49| »   •••debug="true"
|  50| »   •••destdir="bin"
|  51| »   •••classpath="apple.jar;•
|  52| ••••••••••••••••••••••library/jogl-all.jar;•
|  53| •••••���••••••••••••••••library/gluegen-rt.jar"
|  54| »   •••nowarn="true">
|  55| ••••••<!--•kinda•gross,•but•if•not•using•the•JDT,•this•just•ignored•anyway•-->
|  56| ••••••<compilerclasspath•path="${jdt.jar};•${java.mode}/jdtCompilerAdapter.jar"•/>
|  57| ••••••<src•path="src"•/>
|  58| ••••••<include•name="processing/**"•/>
|  59| ••••••<exclude•name="processing/javafx/**"•if="fx.unavailable"•/>
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
```

```
core/README.md
|  98| JavaFX•provides•significantly•better•performance•on•recent•(last•couple•years)•hardware.•Performance•is•drastically•better•than•Java2D•on•retina•displays.•It•makes•heavy•use•of•OpenGL,•so•on•machines•that•have•mediocre•GL•performance•(integrated•graphics,•ultralight•laptops,•that•sort•of•thing),•it•may•even•be•slower•than•Java2D.•But•those•situations•are•growing•more•rare,•especially•for•our•target•audience.
|    | [NORMAL] LineLengthBear:
|    | Line is longer than allowed. (411 > 79)
```

```
build/shared/lib/welcome/sketchbook.html
| 112| ••••••••••</td>
|    | [INFO] HTMLLintBear:
|    | Optional Tags: Omit optional tags (optional): You may remove the closing "td" tag.
```

```
java/src/processing/mode/java/runner/Runner.java
|   4| ••Part•of•the•Processing•project•-•http://processing.org
|    | [NORMAL] InvalidLinkBear:
|    | This link redirects to https://processing.org/
```

```
java/src/processing/mode/java/runner/Runner.java
|    | [NORMAL] FilenameBear:
|    | Filename does not follow snake naming-convention.
```

```
core/README.md
| 152| ####•Questions/To•Do
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
```

```
build/macosx/appbundler/native/main.m
|  83| int•launch(char•*commandName)•{
|  84| 
|  85| ••••//Attempt•to•disable•Inertia•scroll
|  86| ••••//From•https://developer.apple.com/library/mac/releasenotes/DriversKernelHardware/RN-MagicMouse/
|  87| ••••NSUserDefaults•*defaults•=•[NSUserDefaults•standardUserDefaults];
|  88| ••••NSDictionary•*appDefaults•=•[NSDictionary•dictionaryWithObject:@"NO"
|  89| •••••••forKey:@"AppleMomentumScrollSupported"];
|  90| ••••[defaults•registerDefaults:appDefaults];
|  91| 
|  92| ••••//•Get•the•main•bundle
|  93| ••••NSBundle•*mainBundle•=•[NSBundle•mainBundle];
|  94| 
|  95| ••••//•Get•the•main•bundle's•info•dictionary
|  96| ••••NSDictionary•*infoDictionary•=•[mainBundle•infoDictionary];
|  97| 
|  98| ••••//•Set•the•working•directory•based•on•config,•defaulting•to•the•user's•home•directory
|  99| ••••NSString•*workingDir•=•[infoDictionary•objectForKey:@WORKING_DIR];
| 100| ••••if•(workingDir•!=•nil)•{
| 101| ••••••••workingDir•=•[workingDir•stringByReplacingOccurrencesOfString:@APP_ROOT_PREFIX•withString:[mainBundle•bundlePath]];
| 102| ••••}•else•{
| 103| ••••••••workingDir•=•NSHomeDirectory();
| 104| ••••}
| 105| 
| 106| ••••chdir([workingDir•UTF8String]);
| 107| 
| 108| ••••//•execute•privileged
| 109| ••••NSString•*privileged•=•[infoDictionary•objectForKey:@JVM_RUN_PRIVILEGED];
| 110| ••••if•(privileged•!=•nil•&&•getuid()•!=•0)•{
| 111| ••••••••NSDictionary•*error•=•[NSDictionary•new];
| 112| ••••••••NSString•*script•=••[NSString•stringWithFormat:@"do•shell•script•\"\\\"%@\\\"•>•/dev/null•2>&1•&\"•with•administrator•privileges",•[NSString•stringWithCString:commandName•encoding:NSASCIIStringEncoding]];
| 113| ••••••••NSAppleScript•*appleScript•=•[[NSAppleScript•new]•initWithSource:script];
| 114| ••••••••if•([appleScript•executeAndReturnError:&error])•{
| 115| ••••••••••••//•This•means•we•successfully•elevated•the•application•and•can•stop•in•here.
| 116| »   ••••return•0;••//•Should•this•return•'error'•instead?•[fry]
| 117| ••••••••}
| 118| ••••}
| 119| 
| 120| ••••//•Locate•the•JLI_Launch()•function
| 121| ••••NSString•*runtime•=•[infoDictionary•objectForKey:@JVM_RUNTIME_KEY];
| 122| 
| 123| ••••const•char•*libjliPath•=•NULL;
| 124| ••••if•(runtime•!=•nil)•{
| 125| ••••••••NSString•*runtimePath•=•[[[NSBundle•mainBundle]•builtInPlugInsPath]•stringByAppendingPathComponent:runtime];
| 126| ••••••••libjliPath•=•[[runtimePath•stringByAppendingPathComponent:@"Contents/Home/jre/lib/jli/libjli.dylib"]•fileSystemRepresentation];
| 127| ••••}•else•{
| 128| ••••••••libjliPath•=•LIBJLI_DYLIB;
| 129| ••••}
| 130| 
| 131| ••••void•*libJLI•=•dlopen(libjliPath,•RTLD_LAZY);
| 132| 
| 133| ••••JLI_Launch_t•jli_LaunchFxnPtr•=•NULL;
| 134| ••••if•(libJLI•!=•NULL)•{
| 135| ••••••••jli_LaunchFxnPtr•=•dlsym(libJLI,•"JLI_Launch");
| 136| ••••}
| 137| 
| 138| ••••if•(jli_LaunchFxnPtr•==•NULL)•{
| 139| ••••••••[[NSException•exceptionWithName:@JAVA_LAUNCH_ERROR
| 140| ••••••••••••reason:NSLocalizedString(@"JRELoadError",•@UNSPECIFIED_ERROR)
| 141| ••••••••••••userInfo:nil]•raise];
| 142| ••••}
| 143| 
| 144| ••••//•Get•the•main•class•name
| 145| ••••NSString•*mainClassName•=•[infoDictionary•objectForKey:@JVM_MAIN_CLASS_NAME_KEY];
| 146| ••••if•(mainClassName•==•nil)•{
| 147| ••••••••[[NSException•exceptionWithName:@JAVA_LAUNCH_ERROR
| 148| ••••••••••••reason:NSLocalizedString(@"MainClassNameRequired",•@UNSPECIFIED_ERROR)
| 149| ••••••••••••userInfo:nil]•raise];
| 150| ••••}
| 151| 
| 152| ••••//•Set•the•class•path
| 153| ••••NSString•*mainBundlePath•=•[mainBundle•bundlePath];
| 154| ••••NSString•*javaPath•=
| 155| ••••••••[mainBundlePath•stringByAppendingString:@"/Contents/Java"];
| 156| ••••••••//•Changed•Contents/Java•to•the•old•Contents/Resources/Java•[fry]
| 157| ••••••••//[mainBundlePath•stringByAppendingString:@"/Contents/Resources/Java"];
| 158| ••••//•Removed•the•/Classes,•because•the•P5•compiler•(ECJ?)•will•throw•an
| 159| ••••//•error•if•it•doesn't•exist.•But•it's•harmless•to•leave•the•root•dir,
| 160| ••••//•since•it•will•always•exist,•and•I•guess•if•you•wanted•to•put•.class
| 161| ••••//•files•in•there,•they'd•work.•If•I•knew•more•Cocoa,•I'd•just•make•this
| 162| ••••//•an•empty•string•to•start,•to•be•appended•a•few•lines•later.•[fry]
| 163| ••••//NSMutableString•*classPath•=•[NSMutableString•stringWithFormat:@"-Djava.class.path=%@/Classes",•javaPath];
| 164| ••••NSMutableString•*classPath•=•[NSMutableString•stringWithFormat:@"-Djava.class.path=%@",•javaPath];
| 165| 
| 166| ••••NSFileManager•*defaultFileManager•=•[NSFileManager•defaultManager];
| 167| ••••NSArray•*javaDirectoryContents•=
| 168| ••••••••[defaultFileManager•contentsOfDirectoryAtPath:javaPath•error:nil];
| 169| ••••if•(javaDirectoryContents���==•nil)•{
| 170| ••••••••[[NSException•exceptionWithName:@JAVA_LAUNCH_ERROR
| 171| ••••••••••••reason:NSLocalizedString(@"JavaDirectoryNotFound",•@UNSPECIFIED_ERROR)
| 172| ••••••••••••userInfo:nil]•raise];
| 173| ••••}
| 174| 
| 175| ••••for•(NSString•*file•in•javaDirectoryContents)•{
| 176| ••••••••if•([file•hasSuffix:@".jar"])•{
| 177| ••••••••••••[classPath•appendFormat:@":%@/%@",•javaPath,•file];
| 178| ••••••••}
| 179| ••••}
| 180| 
| 181| ••••/*
| 182| ••••//•search•the•'lib'•subfolder•as•well•[fry]
| 183| ••••NSString•*libPath•=
| 184| ••••••[mainBundlePath•stringByAppendingString:@"/Contents/Resources/Java/lib"];
| 185| ••••NSArray•*libDirectoryContents•=
| 186| ••••••[defaultFileManager•contentsOfDirectoryAtPath:libPath•error:nil];
| 187| ••••if•(libDirectoryContents•!=•nil)•{
| 188| ••••••for•(NSString•*file•in•libDirectoryContents)•{
| 189| ••••••••if•([file•hasSuffix:@".jar"])•{
| 190| »   ••[classPath•appendFormat:@":%@/%@",•libPath,•file];
| 191| ••••••••}
| 192| ••••••}
| 193| ••••}
| 194| ••••*/
| 195| 
| 196| ••••//•Set•the•library•path
| 197| ••••NSString•*libraryPath•=•[NSString•stringWithFormat:@"-Djava.library.path=:%@/Contents/Java:%@/Contents/MacOS",•mainBundlePath,•mainBundlePath];
| 198| 
| 199| ••••//•Get•the•VM•options
| 200| ••••NSArray•*options•=•[infoDictionary•objectForKey:@JVM_OPTIONS_KEY];
| 201| ••••if•(options•==•nil)•{
| 202| ••••••••options•=•[NSArray•array];
| 203| ••••}
| 204| 
| 205| ••••//•Get•the•application•arguments
| 206| ••••NSArray•*arguments•=•[infoDictionary•objectForKey:@JVM_ARGUMENTS_KEY];
| 207| ••••if•(arguments•==•nil)•{
| 208| ••••••••arguments•=•[NSArray•array];
| 209| ••••}
| 210| 
| 211| ••••//•Set•OSX•special•folders
| 212| ••••NSArray•*paths•=•NSSearchPathForDirectoriesInDomains(NSLibraryDirectory,
| 213| ••••••••••••NSUserDomainMask,•YES);
| 214| ••••NSString•*basePath•=•[paths•objectAtIndex:0];
| 215| ••••NSString•*libraryDirectory•=•[NSString•stringWithFormat:@"-DLibraryDirectory=%@",•basePath];
| 216| 
| 217| ••••paths•=•NSSearchPathForDirectoriesInDomains(NSDocumentDirectory,
| 218| ••••••••••••NSUserDomainMask,•YES);
| 219| ••••basePath•=•[paths•objectAtIndex:0];
| 220| ••••NSString•*documentsDirectory•=•[NSString•stringWithFormat:@"-DDocumentsDirectory=%@",•basePath];
| 221| 
| 222| ••••paths•=•NSSearchPathForDirectoriesInDomains(NSApplicationSupportDirectory,
| 223| ••••••••••••NSUserDomainMask,•YES);
| 224| ••••basePath•=•[paths•objectAtIndex:0];
| 225| ••••NSString•*applicationSupportDirectory•=•[NSString•stringWithFormat:@"-DApplicationSupportDirectory=%@",•basePath];
| 226| 
| 227| ••••paths•=•NSSearchPathForDirectoriesInDomains(NSCachesDirectory,
| 228| ••••••••••••NSUserDomainMask,•YES);
| 229| ••••basePath•=•[paths•objectAtIndex:0];
| 230| ••••NSString•*cachesDirectory•=•[NSString•stringWithFormat:@"-DCachesDirectory=%@",•basePath];
| 231| 
| 232| ••••NSString•*sandboxEnabled•=•@"true";
| 233| ••••if•([basePath•rangeOfString:@"Containers"].location•==•NSNotFound)•{
| 234| ••••••••sandboxEnabled•=•@"false";
| 235| ••••}
| 236| ••••NSString•*sandboxEnabledVar•=•[NSString•stringWithFormat:@"-DSandboxEnabled=%@",•sandboxEnabled];
| 237| 
| 238| ••••//•Initialize•the•arguments•to•JLI_Launch()
| 239| ••••//•+5•due•to•the•special•directories•and•the•sandbox•enabled•property
| 240| ••••int•argc•=•1•+•[options•count]•+•2•+•[arguments•count]•+•1•+•5;
| 241| ••••char•*argv[argc];
| 242| 
| 243| ••••int•i•=•0;
| 244| ••••argv[i++]•=•commandName;
| 245| ••••argv[i++]•=•strdup([classPath•UTF8String]);
| 246| ••••argv[i++]•=•strdup([libraryPath•UTF8String]);
| 247| ••••argv[i++]•=•strdup([libraryDirectory•UTF8String]);
| 248| ••••argv[i++]•=•strdup([documentsDirectory•UTF8String]);
| 249| ••••argv[i++]•=•strdup([applicationSupportDirectory•UTF8String]);
| 250| ••••argv[i++]•=•strdup([cachesDirectory•UTF8String]);
| 251| ••••argv[i++]•=•strdup([sandboxEnabledVar•UTF8String]);
| 252| 
| 253| ••••for•(NSString•*option•in•options)•{
| 254| ••••••••option•=•[option•stringByReplacingOccurrencesOfString:@APP_ROOT_PREFIX•withString:[mainBundle•bundlePath]];
| 255| ••••••••argv[i++]•=•strdup([option•UTF8String]);
| 256| ••••}
| 257| 
| 258| ••••argv[i++]•=•strdup([mainClassName•UTF8String]);
| 259| 
| 260| ••••for•(NSString•*argument•in•arguments)•{
| 261| ••••••••argument•=•[argument•stringByReplacingOccurrencesOfString:@APP_ROOT_PREFIX•withString:[mainBundle•bundlePath]];
| 262| ••••••••argv[i++]•=•strdup([argument•UTF8String]);
| 263| ••••}
| 264| 
| 265| ••••//•Invoke•JLI_Launch()
| 266| ••••return•jli_LaunchFxnPtr(argc,•argv,
| 267| ••••••••••••••••••••••••••••0,•NULL,
| 268| ••••••••••••••••••••••••••••0,•NULL,
| 269| ••••••••••••••••••••••••••••"",
| 270| ••••••••••••••••••••••••••••"",
| 271| ••••••••••••••••••••••••••••"java",
| 272| ••••••••••••••••••••••••••••"java",
| 273| ••••••••••••••••••••••••••••FALSE,
| 274| ••••••••••••••••••••••••••••FALSE,
| 275| ••••••••••••••••••••••••••••FALSE,
| 276| ••••••••••••••••••••••••••••0);
| 277| }
|    | [NORMAL] ClangComplexityBear:
|    | The function 'launch(char *)' should be simplified. Its cyclomatic complexity is 11 which exceeds maximal recommended value of 8.
```

```
build/macosx/appbundler/native/main.m
|  27| #import•<Cocoa/Cocoa.h>
|    | [MAJOR] ClangBear:
|    | 'Cocoa/Cocoa.h' file not found
```

```

build/macosx/appbundler/native/main.m
|   2| •*•Copyright•2012,•Oracle•and/or•its•affiliates.•All•rights•reserved.
|   3| •*
|   4| •*•DO•NOT•ALTER•OR•REMOVE•COPYRIGHT•NOTICES•OR•THIS•FILE•HEADER.
|   5| •*
|   6| •*•This•code•is•free•software;•you•can•redistribute•it•and/or•modify•it
|   7| •*•under•the•terms•of•the•GNU•General•Public•License•version•2•only,•as
|   8| •*•published•by���the•Free•Software•Foundation.••Oracle•designates•this
|   9| •*•particular•file•as•subject•to•the•"Classpath"•exception•as•provided
|  10| •*•by•Oracle•in•the•LICENSE•file•that•accompanied•this•code.
|  11| •*
|  12| •*•This•code•is•distributed•in•the•hope•that•it•will•be•useful,•but•WITHOUT
|  13| •*•ANY•WARRANTY;•without•even•the•implied•warranty•of•MERCHANTABILITY•or
|  14| •*•FITNESS•FOR•A•PARTICULAR•PURPOSE.••See•the•GNU•General•Public•License
|  15| •*•version•2•for•more•details•(a•copy•is•included•in•the•LICENSE•file•that
|  16| •*•accompanied•this•code).
|  17| •*
|  18| •*•You•should•have•received•a•copy•of•the•GNU•General•Public•License•version
|  19| •*•2•along•with•this•work;•if•not,•write•to•the•Free•Software•Foundation,
|  20| •*•Inc.,•51•Franklin•St,•Fifth•Floor,•Boston,•MA•02110-1301•USA.
|  21| •*
|  22| •*•Please•contact•Oracle,•500•Oracle•Parkway,•Redwood•Shores,•CA•94065•USA
|  23| •*•or•visit•www.oracle.com•if•you•need•additional•information•or•have•any
|  24| •*•questions.
|  25| •*/
|    | [INFO] MatlabIndentationBear:
|    | The indentation could be changed to improve readability.
```

```
build/macosx/appbundler/native/main.m
|  48| ••••••••••••••••••••••••••••••••••••int•jargc,•const•char**•jargv,
|  49| ••••••••••••••••••••••••••••••••••••int•appclassc,•const•char**•appclassv,
|  50| ••••••••••••••••••••••••••••••••••••const•char*•fullversion,
|  51| ••••••••••••••••••••••••••••••••••••const•char*•dotversion,
|  52| ••••••••••••••••••••••••••••••••••••const•char*•pname,
|  53| ••••••••••••••••••••••••••••••••••••const•char*•lname,
|  54| ••••••••••••••••••••••••••••••••••••jboolean•javaargs,
|  55| ••••••••••••••••••••••••••••••••••••jboolean•cpwildcard,
|  56| ••••••••••••••••••••••••••••••••••••jboolean•javaw,
|  57| ••••••••••••••••••••••••••••••••••••jint•ergo);
|    | [INFO] MatlabIndentationBear:
|    | The indentation could be changed to improve readability.
```

# Manual lint removal results

https://travis-ci.org/yukiisbored/processing/builds/181301895

https://clbin.com/77AF0

Status: Green

## File types

Which file types did you succeed to lint (clean)? .java, .md, .xml

Which file types still have errors? .java, .md, .xml

Which bears still report errors? JavaPMDBear, CPDBear, XMLLintBear, MarkdownBear

## Analysis

JavaPMDBear cannot be fixed because the rule sets cannot be defined manually (define the limits), the violations are always Useless Parantheses, If statements without curly braces, Avoid modifiers which are implied, Short names, too many methods, etc. Disabling those requires disabling almost everything so I decided to drop the whole thing instead.

CPDBear is disabled due to massive code duplication.

XMLBear is disabled due to common complaints about Indentation even though they're used for making things look neat.

MarkdownBear is disabled due to an almost 100% rewrite.

In this task, I ignore files that are dependencies/libraries for the project itself (since this is an Ant project and Ant is weird)

## Error log

### JavaPMDBear

```
core/src/processing/data/StringList.java
|   1| package•processing.data;
|    | [NORMAL] JavaPMDBear:
|    | This class has a bunch of public methods and attributes
core/src/processing/data/StringList.java
|  21| public•class•StringList•implements•Iterable<String>•{
|    | [NORMAL] JavaPMDBear:
|    | This class has too many methods, consider refactoring it.
core/src/processing/data/StringList.java
| 226| ••••int•ii•=•0;
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like ii
core/src/processing/data/StringList.java
| 517| ••••••public•float•compare(int•a,•int•b)•{
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like a
core/src/processing/data/StringList.java
| 517| ••••••public•float•compare(int•a,•int•b)•{
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like 
core/src/processing/data/StringList.java
| 523| ••••••public•void•swap(int•a,•int•b)•{
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like a
core/src/processing/data/StringList.java
| 523| ••••••public•void•swap(int•a,•int•b)•{
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like b
|    | *0: Do nothing
|    |  1: Open file(s)
|    |  2: Add ignore comment
|    | Enter number (Ctrl-D to exit): 

core/src/processing/data/StringList.java
| 554| ••••int•ii•=•count•-•1;
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like ii
|    | *0: Do nothing
|    |  1: Open file(s)
|    |  2: Add ignore comment
|    | Enter number (Ctrl-D to exit): 

core/src/processing/data/StringList.java
| 556| ••••••String•t•=•data[i];
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like t
|    | *0: Do nothing
|    |  1: Open file(s)
|    |  2: Add ignore comment
|    | Enter number (Ctrl-D to exit): 

core/src/processing/data/StringList.java
| 572| ••••Random•r•=•new•Random();
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like r
core/src/processing/data/StringList.java
| 742| ••••StringBuilder•sb•=•new•StringBuilder();
|    | [NORMAL] JavaPMDBear:
|    | Avoid variables with short names like sb
core/src/processing/data/XML.java
|  24| 
package•processing.data;
|    | [NORMAL] JavaPMDBear:
|    | This class has a bunch of public methods and attributes
core/src/processing/data/XML.java
|  52| public•class•XML•implements•Serializable•{
|    | [NORMAL] JavaPMDBear:
|    | Avoid really long classes.
core/src/processing/data/XML.java
|  52| public•class•XML•implements•Serializable•{
|    | [NORMAL] JavaPMDBear:
|    | Avoid short class names like XML
core/src/processing/data/XML.java
|  52| public•class•XML•implements•Serializable•{
|    | [NORMAL] JavaPMDBear:
|    | The class 'XML' has a Cyclomatic Complexity of 2 (Highest = 14).
```

### CPDBear

```
core/src/processing/opengl/PJOGL.java
| 720| ••••FALSE•=•GL.GL_FALSE;
| 721| ••••TRUE••=•GL.GL_TRUE;
| 722| 
| 723| ••••INT••••••••••••=•GL2ES2.GL_INT;
| 724| ••••BYTE•••••••••••=•GL.GL_BYTE;
| 725| ••••SHORT••••••••••=•GL.GL_SHORT;
| 726| ••••FLOAT••••••••••=•GL.GL_FLOAT;
| 727| ••••BOOL•••••••••••=•GL2ES2.GL_BOOL;
| 728| ••••UNSIGNED_INT•••=•GL.GL_UNSIGNED_INT;
| 729| ••••UNSIGNED_BYTE••=•GL.GL_UNSIGNED_BYTE;
| 730| ••••UNSIGNED_SHORT•=•GL.GL_UNSIGNED_SHORT;
| 731| 
| 732| ••••RGB•••••••••••••=•GL.GL_RGB;
| 733| ••••RGBA••••••••••••=•GL.GL_RGBA;
| 734| ••••ALPHA•••••••••••=•GL.GL_ALPHA;
| 735| ••••LUMINANCE•••••••=•GL.GL_LUMINANCE;
| 736| ••••LUMINANCE_ALPHA•=•GL.GL_LUMINANCE_ALPHA;
| 737| 
| 738| ••••UNSIGNED_SHORT_5_6_5•••=•GL.GL_UNSIGNED_SHORT_5_6_5;
| 739| ••••UNSIGNED_SHORT_4_4_4_4•=•GL.GL_UNSIGNED_SHORT_4_4_4_4;
| 740| ••••UNSIGNED_SHORT_5_5_5_1•=•GL.GL_UNSIGNED_SHORT_5_5_5_1;
| 741| 
| 742| ••••RGBA4•••=•GL.GL_RGBA4;
| 743| ••••RGB5_A1•=•GL.GL_RGB5_A1;
| 744| ••••RGB565••=•GL.GL_RGB565;
| 745| ••••RGB8••••=•GL.GL_RGB8;
| 746| ••••RGBA8•••=•GL.GL_RGBA8;
| 747| ••••ALPHA8••=•GL.GL_ALPHA8;
| 748| 
| 749| ••••READ_ONLY••=•GL2ES3.GL_READ_ONLY;
| 750| ••••WRITE_ONLY•=•GL.GL_WRITE_ONLY;
| 751| ••••READ_WRITE•=•GL2ES3.GL_READ_WRITE;
| 752| 
| 753| ••••TESS_WINDING_NONZERO•=•GLU.GLU_TESS_WINDING_NONZERO;
| 754| ••••TESS_WINDING_ODD•••••=•GLU.GLU_TESS_WINDING_ODD;
| 755| 
| 756| ••••GENERATE_MIPMAP_HINT•=•GL.GL_GENERATE_MIPMAP_HINT;
| 757| ••••FASTEST••••••••••••••=•GL.GL_FASTEST;
| 758| ••••NICEST•••••••••••••••=•GL.GL_NICEST;
| 759| ••••DONT_CARE••••••••••••=•GL.GL_DONT_CARE;
| 760| 
| 761| ••••VENDOR•••••••••••••••••••=•GL.GL_VENDOR;
| 762| ••••RENDERER•••••••••••••••••=•GL.GL_RENDERER;
| 763| ••••VERSION••••••••••••••••••=•GL.GL_VERSION;
| 764| ••••EXTENSIONS•••••••••••••••=•GL.GL_EXTENSIONS;
| 765| ••••SHADING_LANGUAGE_VERSION•=•GL2ES2.GL_SHADING_LANGUAGE_VERSION;
| 766| 
| 767| ••••MAX_SAMPLES•=•GL.GL_MAX_SAMPLES;
| 768| ••••SAMPLES•••••=•GL.GL_SAMPLES;
| 769| 
| 770| ••••ALIASED_LINE_WIDTH_RANGE•=•GL.GL_ALIASED_LINE_WIDTH_RANGE;
| 771| ••••ALIASED_POINT_SIZE_RANGE•=•GL.GL_ALIASED_POINT_SIZE_RANGE;
| 772| 
| 773| ••••DEPTH_BITS•••=•GL.GL_DEPTH_BITS;
| 774| ••••STENCIL_BITS•=•GL.GL_STENCIL_BITS;
| 775| 
| 776| ••••CCW•=•GL.GL_CCW;
| 777| ••••CW••=•GL.GL_CW;
| 778| 
| 779| ••••VIEWPORT•=•GL.GL_VIEWPORT;
| 780| 
| 781| ••••ARRAY_BUFFER•••••••••=•GL.GL_ARRAY_BUFFER;
| 782| ••••ELEMENT_ARRAY_BUFFER•=•GL.GL_ELEMENT_ARRAY_BUFFER;
| 783| ••••PIXEL_PACK_BUFFER••••=•GL2ES3.GL_PIXEL_PACK_BUFFER;
| 784| 
| 785| ••••MAX_VERTEX_ATTRIBS••=•GL2ES2.GL_MAX_VERTEX_ATTRIBS;
| 786| 
| 787| ••••STATIC_DRAW••=•GL.GL_STATIC_DRAW;
| 788| ••••DYNAMIC_DRAW•=•GL.GL_DYNAMIC_DRAW;
| 789| ••••STREAM_DRAW••=•GL2ES2.GL_STREAM_DRAW;
| 790| ••••STREAM_READ••=•GL2ES3.GL_STREAM_READ;
| 791| 
| 792| ••••BUFFER_SIZE••=•GL.GL_BUFFER_SIZE;
| 793| ••••BUFFER_USAGE•=•GL.GL_BUFFER_USAGE;
| 794| 
| 795| ••••POINTS•••••••••=•GL.GL_POINTS;
| 796| ••••LINE_STRIP•••••=•GL.GL_LINE_STRIP;
| 797| ••••LINE_LOOP••••••=•GL.GL_LINE_LOOP;
| 798| ••••LINES••••••••••=•GL.GL_LINES;
| 799| ••••TRIANGLE_FAN•••=•GL.GL_TRIANGLE_FAN;
| 800| ••••TRIANGLE_STRIP•=•GL.GL_TRIANGLE_STRIP;
| 801| ••••TRIANGLES••••••=•GL.GL_TRIANGLES;
| 802| 
| 803| ••••CULL_FACE••••••=•GL.GL_CULL_FACE;
| 804| ••••FRONT••••••••••=•GL.GL_FRONT;
| 805| ••••BACK•••••••••••=•GL.GL_BACK;
| 806| ••••FRONT_AND_BACK•=•GL.GL_FRONT_AND_BACK;
| 807| 
| 808| ••••POLYGON_OFFSET_FILL•=•GL.GL_POLYGON_OFFSET_FILL;
| 809| 
| 810| ••••UNPACK_ALIGNMENT•=•GL.GL_UNPACK_ALIGNMENT;
| 811| ••••PACK_ALIGNMENT•••=•GL.GL_PACK_ALIGNMENT;
| 812| 
| 813| ••••TEXTURE_2D••••••••=•GL.GL_TEXTURE_2D;
| 814| ••••TEXTURE_RECTANGLE•=•GL2GL3.GL_TEXTURE_RECTANGLE;
| 815| 
| 816| ••••TEXTURE_BINDING_2D••••••••=•GL.GL_TEXTURE_BINDING_2D;
| 817| ••••TEXTURE_BINDING_RECTANGLE•=•GL2GL3.GL_TEXTURE_BINDING_RECTANGLE;
| 818| 
| 819| ••••MAX_TEXTURE_SIZE•••••••••••=•GL.GL_MAX_TEXTURE_SIZE;
| 820| ••••TEXTURE_MAX_ANISOTROPY•••••=•GL.GL_TEXTURE_MAX_ANISOTROPY_EXT;
| 821| ••••MAX_TEXTURE_MAX_ANISOTROPY•=•GL.GL_MAX_TEXTURE_MAX_ANISOTROPY_EXT;
| 822| 
| 823| ••••MAX_VERTEX_TEXTURE_IMAGE_UNITS•••=•GL2ES2.GL_MAX_VERTEX_TEXTURE_IMAGE_UNITS;
| 824| ••••MAX_TEXTURE_IMAGE_UNITS••••••••••=•GL2ES2.GL_MAX_TEXTURE_IMAGE_UNITS;
| 825| ••••MAX_COMBINED_TEXTURE_IMAGE_UNITS•=•GL2ES2.GL_MAX_COMBINED_TEXTURE_IMAGE_UNITS;
| 826| 
| 827| ••••NUM_COMPRESSED_TEXTURE_FORMATS•=•GL.GL_NUM_COMPRESSED_TEXTURE_FORMATS;
| 828| ••••COMPRESSED_TEXTURE_FORMATS•••••=•GL.GL_COMPRESSED_TEXTURE_FORMATS;
| 829| 
| 830| ••••NEAREST•••••••••••••••=•GL.GL_NEAREST;
| 831| ••••LINEAR••••••••••••••••=•GL.GL_LINEAR;
| 832| ••••LINEAR_MIPMAP_NEAREST•=•GL.GL_LINEAR_MIPMAP_NEAREST;
| 833| ••••LINEAR_MIPMAP_LINEAR••=•GL.GL_LINEAR_MIPMAP_LINEAR;
| 834| 
| 835| ••••CLAMP_TO_EDGE•=•GL.GL_CLAMP_TO_EDGE;
| 836| ••••REPEAT••••••••=•GL.GL_REPEAT;
| 837| 
| 838| ••••TEXTURE0•••••••••••=•GL.GL_TEXTURE0;
| 839| ••••TEXTURE1•••••••••••=•GL.GL_TEXTURE1;
| 840| ••••TEXTURE2•••••••••••=•GL.GL_TEXTURE2;
| 841| ••••TEXTURE3•••••••••••=•GL.GL_TEXTURE3;

core/src/processing/opengl/PJOGL.java
| 898| ••••BLEND•••••••••••••••=•GL.GL_BLEND;
| 899| ••••ONE•••••••••••••••••=•GL.GL_ONE;
| 900| ••••ZERO••••••••••••••••=•GL.GL_ZERO;
| 901| ••••SRC_ALPHA•••••••••••=•GL.GL_SRC_ALPHA;
| 902| ••••DST_ALPHA•••••••••••=•GL.GL_DST_ALPHA;
| 903| ••••ONE_MINUS_SRC_ALPHA•=•GL.GL_ONE_MINUS_SRC_ALPHA;
| 904| ••••ONE_MINUS_DST_COLOR•=•GL.GL_ONE_MINUS_DST_COLOR;
| 905| ••••ONE_MINUS_SRC_COLOR•=•GL.GL_ONE_MINUS_SRC_COLOR;
| 906| ••••DST_COLOR•••••••••••=•GL.GL_DST_COLOR;
| 907| ••••SRC_COLOR•••••••••••=•GL.GL_SRC_COLOR;
| 908| 
| 909| ••••SAMPLE_ALPHA_TO_COVERAGE•=•GL.GL_SAMPLE_ALPHA_TO_COVERAGE;
| 910| ••••SAMPLE_COVERAGE••••••••••=•GL.GL_SAMPLE_COVERAGE;
| 911| 
| 912| ••••KEEP••••••=•GL.GL_KEEP;
| 913| ••••REPLACE•••=•GL.GL_REPLACE;
| 914| ••••INCR••••••=•GL.GL_INCR;
| 915| ••••DECR••••••=•GL.GL_DECR;
| 916| ••••INVERT••••=•GL.GL_INVERT;
| 917| ••••INCR_WRAP•=•GL.GL_INCR_WRAP;
| 918| ••••DECR_WRAP•=•GL.GL_DECR_WRAP;
| 919| ••••NEVER•••••=•GL.GL_NEVER;
| 920| ••••ALWAYS••••=•GL.GL_ALWAYS;
| 921| 
| 922| ••••EQUAL••••=•GL.GL_EQUAL;
| 923| ••••LESS•••••=•GL.GL_LESS;
| 924| ••••LEQUAL•••=•GL.GL_LEQUAL;
| 925| ••••GREATER••=•GL.GL_GREATER;
| 926| ••••GEQUAL•••=•GL.GL_GEQUAL;
| 927| ••••NOTEQUAL•=•GL.GL_NOTEQUAL;
| 928| 
| 929| ••••FUNC_ADD••••••••••••••=•GL.GL_FUNC_ADD;
| 930| ••••FUNC_MIN••••••••••••••=•GL2ES3.GL_MIN;
| 931| ••••FUNC_MAX••••••••••••••=•GL2ES3.GL_MAX;
| 932| ••••FUNC_REVERSE_SUBTRACT•=•GL.GL_FUNC_REVERSE_SUBTRACT;
| 933| ••••FUNC_SUBTRACT•••••••••=•GL.GL_FUNC_SUBTRACT;
| 934| 
| 935| ••••DITHER•=•GL.GL_DITHER;
| 936| 
| 937| ••••CONSTANT_COLOR•••••••••••=•GL2ES2.GL_CONSTANT_COLOR;
| 938| ••••CONSTANT_ALPHA•••••••••••=•GL2ES2.GL_CONSTANT_ALPHA;
| 939| ••••ONE_MINUS_CONSTANT_COLOR•=•GL2ES2.GL_ONE_MINUS_CONSTANT_COLOR;
| 940| ••••ONE_MINUS_CONSTANT_ALPHA•=•GL2ES2.GL_ONE_MINUS_CONSTANT_ALPHA;
| 941| ••••SRC_ALPHA_SATURATE•••••••=•GL.GL_SRC_ALPHA_SATURATE;
| 942| 
| 943| ••••SCISSOR_TEST••••=•GL.GL_SCISSOR_TEST;
| 944| ••••STENCIL_TEST••••=•GL.GL_STENCIL_TEST;
| 945| ••••DEPTH_TEST••••••=•GL.GL_DEPTH_TEST;
| 946| ••••DEPTH_WRITEMASK•=•GL.GL_DEPTH_WRITEMASK;
| 947| 
| 948| ••••COLOR_BUFFER_BIT•••=•GL.GL_COLOR_BUFFER_BIT;
| 949| ••••DEPTH_BUFFER_BIT•••=•GL.GL_DEPTH_BUFFER_BIT;
| 950| ••••STENCIL_BUFFER_BIT•=•GL.GL_STENCIL_BUFFER_BIT;
| 951| 
| 952| ••••FRAMEBUFFER••••••••=•GL.GL_FRAMEBUFFER;
| 953| ••••COLOR_ATTACHMENT0••=•GL.GL_COLOR_ATTACHMENT0;
| 954| ••••COLOR_ATTACHMENT1••=•GL2ES2.GL_COLOR_ATTACHMENT1;
| 955| ••••COLOR_ATTACHMENT2••=•GL2ES2.GL_COLOR_ATTACHMENT2;
| 956| ••••COLOR_ATTACHMENT3••=•GL2ES2.GL_COLOR_ATTACHMENT3;
| 957| ••••RENDERBUFFER•••••••=•GL.GL_RENDERBUFFER;
| 958| ••••DEPTH_ATTACHMENT•••=•GL.GL_DEPTH_ATTACHMENT;
| 959| ••••STENCIL_ATTACHMENT•=•GL.GL_STENCIL_ATTACHMENT;
| 960| ••••READ_FRAMEBUFFER•••=•GL.GL_READ_FRAMEBUFFER;
| 961| ••••DRAW_FRAMEBUFFER•••=•GL.GL_DRAW_FRAMEBUFFER;
| 962| 
| 963| ••••RGBA8••••••••••••=•GL.GL_RGBA8;
| 964| ••••DEPTH24_STENCIL8•=•GL.GL_DEPTH24_STENCIL8;
| 965| 
| 966| ••••DEPTH_COMPONENT•••=•GL2ES2.GL_DEPTH_COMPONENT;
| 967| ••••DEPTH_COMPONENT16•=•GL.GL_DEPTH_COMPONENT16;
| 968| ••••DEPTH_COMPONENT24•=•GL.GL_DEPTH_COMPONENT24;
| 969| ••••DEPTH_COMPONENT32•=•GL.GL_DEPTH_COMPONENT32;
| 970| 
| 971| ••••STENCIL_INDEX••=•GL2ES2.GL_STENCIL_INDEX;
| 972| ••••STENCIL_INDEX1•=•GL.GL_STENCIL_INDEX1;
| 973| ••••STENCIL_INDEX4•=•GL.GL_STENCIL_INDEX4;
| 974| ••••STENCIL_INDEX8•=•GL.GL_STENCIL_INDEX8;
| 975| 
| 976| ••••DEPTH_STENCIL•=•GL.GL_DEPTH_STENCIL;
| 977| 
| 978| ••••FRAMEBUFFER_COMPLETE••••••••••••••••••••••=•GL.GL_FRAMEBUFFER_COMPLETE;
| 979| ••••FRAMEBUFFER_INCOMPLETE_ATTACHMENT•••••••••=•GL.GL_FRAMEBUFFER_INCOMPLETE_ATTACHMENT;
| 980| ••••FRAMEBUFFER_INCOMPLETE_MISSING_ATTACHMENT•=•GL.GL_FRAMEBUFFER_INCOMPLETE_MISSING_ATTACHMENT;
| 981| ••••FRAMEBUFFER_INCOMPLETE_DIMENSIONS•••••••••=•GL.GL_FRAMEBUFFER_INCOMPLETE_DIMENSIONS;
| 982| ••••FRAMEBUFFER_INCOMPLETE_FORMATS••••••••••••=•GL.GL_FRAMEBUFFER_INCOMPLETE_FORMATS;
| 983| ••••FRAMEBUFFER_INCOMPLETE_DRAW_BUFFER••••••••=•GL2GL3.GL_FRAMEBUFFER_INCOMPLETE_DRAW_BUFFER;
| 984| ••••FRAMEBUFFER_INCOMPLETE_READ_BUFFER••••••••=•GL2GL3.GL_FRAMEBUFFER_INCOMPLETE_READ_BUFFER;
| 985| ••••FRAMEBUFFER_UNSUPPORTED•••••••••••••••••••=•GL.GL_FRAMEBUFFER_UNSUPPORTED;
| 986| 
| 987| ••••FRAMEBUFFER_ATTACHMENT_OBJECT_TYPE•••••••••••=•GL.GL_FRAMEBUFFER_ATTACHMENT_OBJECT_TYPE;
| 988| ••••FRAMEBUFFER_ATTACHMENT_OBJECT_NAME•••••••••••=•GL.GL_FRAMEBUFFER_ATTACHMENT_OBJECT_NAME;
| 989| ••••FRAMEBUFFER_ATTACHMENT_TEXTURE_LEVEL•••••••••=•GL.GL_FRAMEBUFFER_ATTACHMENT_TEXTURE_LEVEL;
| 990| ••••FRAMEBUFFER_ATTACHMENT_TEXTURE_CUBE_MAP_FACE•=•GL.GL_FRAMEBUFFER_ATTACHMENT_TEXTURE_CUBE_MAP_FACE;
| 991| 
| 992| ••••RENDERBUFFER_WIDTH•••••••••••=•GL.GL_RENDERBUFFER_WIDTH;
| 993| ••••RENDERBUFFER_HEIGHT••••••••••=•GL.GL_RENDERBUFFER_HEIGHT;
| 994| ••••RENDERBUFFER_RED_SIZE••••••••=•GL.GL_RENDERBUFFER_RED_SIZE;
| 995| ••••RENDERBUFFER_GREEN_SIZE••••••=•GL.GL_RENDERBUFFER_GREEN_SIZE;
| 996| ••••RENDERBUFFER_BLUE_SIZE•••••••=•GL.GL_RENDERBUFFER_BLUE_SIZE;
| 997| ••••RENDERBUFFER_ALPHA_SIZE••••••=•GL.GL_RENDERBUFFER_ALPHA_SIZE;
| 998| ••••RENDERBUFFER_DEPTH_SIZE••••••=•GL.GL_RENDERBUFFER_DEPTH_SIZE;
| 999| ••••RENDERBUFFER_STENCIL_SIZE••••=•GL.GL_RENDERBUFFER_STENCIL_SIZE;
|1000| ••••RENDERBUFFER_INTERNAL_FORMAT•=•GL.GL_RENDERBUFFER_INTERNAL_FORMAT;
|1001| 
|1002| ••••MULTISAMPLE••••=•GL.GL_MULTISAMPLE;
|1003| ••••LINE_SMOOTH••••=•GL.GL_LINE_SMOOTH;
|1004| ••••POLYGON_SMOOTH•=•GL2GL3.GL_POLYGON_SMOOTH;
|1005| 
|1006| ••••SYNC_GPU_COMMANDS_COMPLETE•=•GL3ES3.GL_SYNC_GPU_COMMANDS_COMPLETE;
|1007| ••••ALREADY_SIGNALED•••••••••••=•GL3ES3.GL_ALREADY_SIGNALED;
|1008| ••••CONDITION_SATISFIED••••••••=•GL3ES3.GL_CONDITION_SATISFIED;
|1009| ••}
|1010| 
|1011| ••///////////////////////////////////////////////////////////
|1012| 
|1013| ••//•Special•Functions
|1014| 
|1015| ••@Override
|1016| ••public•void•flush()•{
|1017| ••••gl.glFlush();
|1018| ••}
|1019| 
|    | [NORMAL] CPDBear:
|    | Duplicate code found.
```

### XMLBear

```
|    | XML can be formatted better.
|----|    | /app/build/build.xml
|    |++++| /app/build/build.xml
|1370|1370|         <include name="processing/**" />
|1371|1371|       </packageset>
|1372|1372|       <packageset dir="../java/libraries/io/src">
|1373|    |-        <include name="antlr/**" />
|1374|    |-        <include name="processing/**" />
|    |1373|+        <include name="antlr/**"/>
|    |1374|+        <include name="processing/**"/>
|1375|1375|       </packageset>
|1376|1376|       <packageset dir="../java/libraries/net/src">
|1377|1377|         <include name="antlr/**" />
[INFO][11:00:29] Applied 'ShowPatchAction' on 'build/build.xml' from 'XMLBear'.
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
|----|    | /app/build/build.xml
|    |++++| /app/build/build.xml
|1374|1374|         <include name="processing/**" />
|1375|1375|       </packageset>
|1376|1376|       <packageset dir="../java/libraries/net/src">
|1377|    |-        <include name="antlr/**" />
|1378|    |-        <include name="processing/**" />
|    |1377|+        <include name="antlr/**"/>
|    |1378|+        <include name="processing/**"/>
|1379|1379|       </packageset>
|1380|1380|       <packageset dir="../java/libraries/pdf/src">
|1381|1381|         <include name="antlr/**" />
[INFO][11:00:29] Applied 'ShowPatchAction' on 'build/build.xml' from 'XMLBear'.
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
|----|    | /app/build/build.xml
|    |++++| /app/build/build.xml
|1378|1378|         <include name="processing/**" />
|1379|1379|       </packageset>
|1380|1380|       <packageset dir="../java/libraries/pdf/src">
|1381|    |-        <include name="antlr/**" />
|1382|    |-        <include name="processing/**" />
|    |1381|+        <include name="antlr/**"/>
|    |1382|+        <include name="processing/**"/>
|1383|1383|       </packageset>
|1384|1384|       <packageset dir="../java/libraries/serial/src">
|1385|1385|         <include name="antlr/**" />
[INFO][11:00:29] Applied 'ShowPatchAction' on 'build/build.xml' from 'XMLBear'.
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
|----|    | /app/build/build.xml
|    |++++| /app/build/build.xml
|1382|1382|         <include name="processing/**" />
|1383|1383|       </packageset>
|1384|1384|       <packageset dir="../java/libraries/serial/src">
|1385|    |-        <include name="antlr/**" />
|1386|    |-        <include name="processing/**" />
|    |1385|+        <include name="antlr/**"/>
|    |1386|+        <include name="processing/**"/>
|1387|1387|       </packageset>
|1388|1388|       <packageset dir="../java/libraries/svg/src">
|1389|1389|         <include name="antlr/**" />
[INFO][11:00:29] Applied 'ShowPatchAction' on 'build/build.xml' from 'XMLBear'.
|    | [NORMAL] XMLBear:
|    | XML can be formatted better.
|----|    | /app/build/build.xml
|    |++++| /app/build/build.xml
|1386|1386|         <include name="processing/**" />
|1387|1387|       </packageset>
|1388|1388|       <packageset dir="../java/libraries/svg/src">
|1389|    |-        <include name="antlr/**" />
|1390|    |-        <include name="processing/**" />
|    |1389|+        <include name="antlr/**"/>
|    |1390|+        <include name="processing/**"/>
|1391|1391|       </packageset>
|1392|1392|     </javadoc>
|1393|1393| 
|    | [NORMAL] XMLBear:
[INFO][11:00:29] Applied 'ShowPatchAction' on 'build/build.xml' from 'XMLBear'.
|    | XML can be formatted better.
|----|    | /app/build/build.xml
|    |++++| /app/build/build.xml
|1436|1436|   <!-- Run It!       -->
|1437|1437|   <!-- - - - - - - - -->
|1438|1438|   
|1439|    |-  <target name="clean" description="Perform a spring cleaning" 
|1440|    |-          depends="linux-clean, windows-clean, macosx-clean, subprojects-clean">
|    |1439|+  <target name="clean" description="Perform a spring cleaning" depends="linux-clean, windows-clean, macosx-clean, subprojects-clean">
|1441|1440|   </target>
|1442|1441| 
|1443|1442| </project>
```

### MarkdownBear

```
[INFO][11:01:34] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|   4|   4| This is the official source code for the [Processing](http://processing.org) Development Environment (PDE), 
|   5|   5| the “core” and the libraries that are included with the [download](http://processing.org/download).
|   6|   6| 
|   7|    |-__I've found a bug!__ 
|    |   7|+**I've found a bug!** 
|   8|   8| Let us know [here](https://github.com/processing/processing/issues) (after first checking if someone has already posted a similar problem). 
|   9|   9| If it's a documentation, web site, or examples problem, take that up with folks [here](https://github.com/processing/processing-docs/issues). 
|  10|  10| There are also separate locations for [Android Mode](https://github.com/processing/processing-android/issues), or the [Video](https://github.com/processing/processing-video/issues) and [Sound](https://github.com/processing/processing-sound/issues) libraries. 
[INFO][11:01:34] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  10|  10| There are also separate locations for [Android Mode](https://github.com/processing/processing-android/issues), or the [Video](https://github.com/processing/processing-video/issues) and [Sound](https://github.com/processing/processing-sound/issues) libraries. 
|  11|  11| The [processing.js](http://processingjs.org) project is not affiliated with us, but you can find their issue tracker [here](https://github.com/processing-js/processing-js/issues).
|  12|  12| 
|  13|    |-__That [processing-bugs](https://github.com/processing-bugs) fella is a damn liar.__ 
|    |  13|+**That [processing-bugs](https://github.com/processing-bugs) fella is a damn liar.** 
|  14|  14| The issues list has been imported from Google Code, so there are many spurious references 
|  15|  15| amongst them since the numbering changed. Basically, any time you see references to 
|  16|  16| changes made by [processing-bugs](https://github.com/processing-bugs), it may be somewhat suspect.
[INFO][11:01:34] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  17|  17| Over time this will clean itself up as bugs are fixed and new issues are added from within Github.
|  18|  18| Help speed this process along by helping us!
|  19|  19| 
|  20|    |-__Please help.__
|    |  20|+**Please help.**
|  21|  21| The instructions for building the source [are here](https://github.com/processing/processing/wiki/Build-Instructions). 
|  22|  22| Please help us fix problems, and if you're submitting code, following the [style guidelines](https://github.com/processing/processing/wiki/Style-Guidelines) helps save us a lot of time.
|  23|  23| 
[INFO][11:01:34] Applied 'ShowPatchAction' on 'README.md' from 'MarkdownBear'.
|    | [NORMAL] MarkdownBear:
|    | The text does not comply to the set style.
|----|    | /app/README.md
|    |++++| /app/README.md
|  21|  21| The instructions for building the source [are here](https://github.com/processing/processing/wiki/Build-Instructions). 
|  22|  22| Please help us fix problems, and if you're submitting code, following the [style guidelines](https://github.com/processing/processing/wiki/Style-Guidelines) helps save us a lot of time.
|  23|  23| 
|  24|    |-__And finally...__
|    |  24|+**And finally...**
|  25|  25| Someday we'll also fix all these bugs, throw together hundreds of unit tests, and get rich off all this stuff that we're giving away for free. But not today.
|  26|  26| 
|  27|  27| So in the meantime, I ask for your patience, 
```
