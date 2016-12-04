[sans-whitespace.diff](https://clbin.com/ex3l4) [with-whitespace.diff](https://clbin.com/G97Ig)

Most of the problems that are automatically fixed are Filenames (change CamelCase to snake_case), Markdown issues (like using `#` headings instead of `=======`), Links that uses `http://` over `https://`, XML Indentation problem.

Example of Markdown issues that are fixed:
```
-Processing
-==========
+# Processing
```
Example of XML problems that are fixed:
```
-    <javac source="1.8"
-          target="1.8"
-          destdir="bin" 
-          excludes="**/tools/format/**" 
-          encoding="UTF-8" 
-          includeAntRuntime="false" 
-          classpath="../core/library/core.jar; 
-                      ../core/apple.jar; 
-                      lib/ant.jar; 
-                      lib/ant-launcher.jar; 
-                      lib/jna.jar;
-                      lib/jna-platform.jar"
-          debug="on"
-          nowarn="true"
-          compiler="org.eclipse.jdt.core.JDTCompilerAdapter">
+    <javac source="1.8" target="1.8" destdir="bin" excludes="**/tools/format/**" encoding="UTF-8" includeAntRuntime="false" classpath="../core/library/core.jar;                        ../core/apple.jar;                        lib/ant.jar;                        lib/ant-launcher.jar;                        lib/jna.jar;                       lib/jna-platform.jar" debug="on" nowarn="true" compiler="org.eclipse.jdt.core.JDTCompilerAdapter">
       <src path="src"/>
-      <compilerclasspath path="../java/mode/org.eclipse.jdt.core.jar; 
-                               ../java/mode/jdtCompilerAdapter.jar" />
+      <compilerclasspath path="../java/mode/org.eclipse.jdt.core.jar;                                 ../java/mode/jdtCompilerAdapter.jar"/>
```
Example of "Invalid" Link that are fixed:
```
-        // http://code.google.com/p/processing/issues/detail?id=283
+        // https://code.google.com/archive/p/processing/issues/283
```

