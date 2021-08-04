## Maven Shading Method
This process is better, it doesn't require users to install MicroLib in their plugins folder.

This process requires Maven, you should also understand how to use it.

1. Add the JitPack repository
```
<repository>
  <id>jitpack.io</id>
  <url>https://jitpack.io</url>
</repository>
```

2. Add the MicroLib dependency
See the [JitPack](https://jitpack.io/#lokka30/MicroLib/) page to see what versions you can use.
```
<dependency>
  <groupId>com.github.lokka30</groupId>
  <artifactId>MicroLib</artifactId>
  <version>put latest version here</version>
</dependency>
```

3. Maven shade plugin
Notes:
* This puts MicroLib into your plugin's built .jar file.
* It is configured below to relocate the shaded package so that it does not conflict with other plugins that also shade MicroLib
* Make sure you change `YOUR.GROUPID.HERE` with e.g. `me.example.spigotplugin`.
```
<build>
    <plugins>
        <plugin>
            <groupId>org.apache.maven.plugins</groupId>
            <artifactId>maven-shade-plugin</artifactId>
            <version>3.1.0</version>
            <configuration>
                <relocations>
                    <relocation>
                        <pattern>me.lokka30.microlib</pattern>
                        <shadedPattern>${project.groupid}.microlib</shadedPattern>
                    </relocation>
                </relocations>
            </configuration>
            <executions>
                <execution>
                    <phase>package</phase>
                    <goals>
                        <goal>shade</goal>
                    </goals>
                    <configuration>
                        <createDependencyReducedPom>false</createDependencyReducedPom>
                    </configuration>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

## Dependency Method
(in `plugin.yml`)

* If your plugin **requires** MicroLib to be installed, add:
`depend: [MicroLib]`

* If your plugin **can** use but does not *require* MicroLib to be installed, add:
`softdepend: [MicroLib]`

Then, just add the microlib .jar file in your IDE. :)


## Done
Too easy!