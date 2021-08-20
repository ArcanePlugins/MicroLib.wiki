## Maven Shading Method
This process is better, it doesn't require users to install MicroLib in their plugins folder.

This process requires Maven, you should also understand how to use it.

1. Add the JitPack repository
```xml
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```

2. Add the MicroLib dependency
See the [JitPack](https://jitpack.io/#lokka30/MicroLib/) page to see what versions you can use.
```xml
<dependency>
  <groupId>com.github.lokka30</groupId>
  <artifactId>MicroLib</artifactId>
  <version>put latest version here</version>
</dependency>
```

3. Maven shade plugin
Notes:
* This puts MicroLib into your plugin's built .jar file.
* It is configured below to relocate the shaded package so that it does not conflict with other plugins that also shade MicroLib.
* If you do not relocate MicroLib within your project then it will conflict with any other projects using MicroLib.
```xml
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.2.4</version>
            <configuration>
                <relocations>
                    <relocation>
                        <pattern>me.lokka30.microlib</pattern>
                        <shadedPattern>${project.groupId}.microlib</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
        </plugin>
    </plugins>
</build>
```

## Dependency Method
(in `plugin.yml`)

* If your plugin **requires** MicroLib to be installed, add:
```yaml
depend: [MicroLib]
```

* If your plugin uses MicroLib but **does not require** it to be installed, add:
```yaml
softdepend: [MicroLib]
```

Then, just add the microlib .jar file in your project's libraries in your IDE. :)