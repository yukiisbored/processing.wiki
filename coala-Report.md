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