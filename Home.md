<h1> What is Gradle </h1>
In short Gradle is <a href="https://ant.apache.org">Apache Ant</a> + <a href="https://maven.apache.org">Maven</a>. You can use it to manage your project dependencies and add custom task scripts to help you auto-test and auto-deployment.

<h1> What should I know in this project </h1>
In this project, Add the only thing you may do is adding the dependency. Here is the example for you to know how to add the dependency.
<h2> How to add dependency </h2>
If you know Maven, it will be easy for you.
In Maven, we add dependencies in the following way:

```XML
<dependency>  
<groupId>junit</groupId>  
<artifactId>junit</artifactId>
<version>4.12</version>  
<scope>test</scope>    
</dependency>   
```


Similarly, in gradle we also need <b>groupId</b>, <b>artifactId</b>, <b>version</b> and <b>scope</b>. In gradle we do in the following way: <br />
<div>
<code>testCompile group:'junit', name:'junit', version:'4.12'</code>
</div>
<br />
Or directly write
<div>
<code>testCompile 'junit:junit:4.12'</code>
</div>
<br />
Really easy, right? <br />

<h2>How to add extra source set for our project</h2>
This is also really easy. You can open build.gradle file and edit this block: <br/>
<div>
sourceSets {<br />
&nbsp;&nbsp;main { <br />
&nbsp;&nbsp;&nbsp;&nbsp;java { <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;srcDirs = ['src/main/java', 'path/to/your/new dir'] <br />
&nbsp;&nbsp;&nbsp;&nbsp;} <br />
&nbsp;&nbsp;&nbsp;&nbsp;resources { <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;srcDirs = ['path/to/your/resources dir'] <br />
&nbsp;&nbsp;&nbsp;&nbsp;} <br />
&nbsp;&nbsp;} <br />
} <br />
</div>
<br />
<h2> How to write script in Gradle? </h2>
If you interested in Gralde script, you can just check the manual book on <a href="https://docs.gradle.org/current/userguide/userguide.html">Gradle official site.</a>