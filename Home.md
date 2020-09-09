Language config framework for Bukkit, Bungee and standalone java programs.

Has the ability to select the correct locale depending on the user.

## Examples
Lang is available on many different platforms natively but you can of course implement it directly for the platform of your choice. PRs welcome!
- Bukkit
- Bungee
- Velocity
- Standalone

## Maven Info

```xml
<repository>
    <id>minebench-repo</id>
    <url>https://repo.minebench.de/</url>
</repository>

<dependency>
    <groupId>de.themoep.utils</groupId>
    <artifactId>lang-[bukkit|bungee|velocity|simple]</artifactId>
    <version>check-for-latest</version>
    <scope>compile</scope>
</dependency>
```