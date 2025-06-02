There are two ways to install Fahmatrix:

### Note: This Example assumes the latest version is 0.1.5

## 1. Download JAR from GitHub Releases
1. Visit the [Releases page](https://github.com/moustafa-nasr/fahmatrix/releases)
1. Download the latest fahmatrix-x.x.x.jar file
1. Add it to your project's classpath manually

## 2. Build from Source
Clone the repository and build it locally:

    git clone https://github.com/moustafa-nasr/fahmatrix.git
    cd fahmatrix
    ./gradlew build

You’ll find the compiled .jar in:

    build/libs/fahmatrix-<version>.jar

##  3. Online using Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/moustafa-nasr/Fahmatrix/blob/main/FahmatrixExample.ipynb)


## 4. Add using Maven

Add to pom.xml before <\/dependencies>

```xml
<dependency>
  <groupId>com.fahmatrix</groupId>
  <artifactId>fahmatrix</artifactId>
  <version>0.1.5</version>
</dependency>
```

## 5. Add using Gradle for Java Projects

Add to build.gradle inside dependencies{ }

```java
  implementation 'com.fahmatrix:fahmatrix:0.1.5'
```

## 6. Add using Gradle for Kotlin Projects

Add to build.gradle.kts inside dependencies{ }

```kotlin
  implementation("com.fahmatrix:fahmatrix:0.1.5")
```

## 7. Add using Maven by jitpack.io 

Add to pom.xml

```xml
	<repositories>
		<repository>
		    <id>jitpack.io</id>
		    <url>https://jitpack.io</url>
		</repository>
	</repositories>
```
then add to pom.xml before <\/dependencies>

```xml
  	<dependency>
	    <groupId>com.github.moustafa-nasr</groupId>
	    <artifactId>Fahmatrix</artifactId>
	    <version>v0.1.5</version>
	</dependency>

```

## 8. Add using Gradle (Java) by jitpack.io 

Add to build.gradle

```java

    dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
```
then add to build.gradle inside dependencies{ }

```java
	implementation 'com.github.moustafa-nasr:Fahmatrix:v0.1.5'
```

## 9. Add using Gradle (Kotlin) by jitpack.io 

Add to build.gradle.kts

```kotlin
	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url = uri("https://jitpack.io") }
		}
	}
```
then add to build.gradle.kts inside dependencies{ }

```kotlin
	implementation("com.github.moustafa-nasr:Fahmatrix:v0.1.5")
```

