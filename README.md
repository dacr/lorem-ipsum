# Lorem ipsum [![License][licenseImg]][licenseLink] [![Maven][mavenImg]][mavenLink]

Lorem ipsum dolor sit amet, consectetur adipiscing elit,
sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris
nisi ut aliquip ex ea.

Sed ut perspiciatis unde omnis iste natus error sit voluptatem
accusantium doloremque laudantium, totam rem aperiam, eaque ipsa quae
ab illo inventore veritatis et quasi architecto beatae vitae dicta
sunt explicabo. Nemo enim ipsam voluptatem quia voluptas sit aspernatur
aut odit aut fugit, sed quia consequuntur magni dolores eos qui
ratione voluptatem sequi nesciunt.

Using this library in an sbt project :

Add the dependency to your project's `build.sbt` (this example uses Scala 3.5.1):

```scala
libraryDependencies += "fr.janalyse" %% "lorem-ipsum" % "1.0.7"
```

Reload the sbt project in your IDE so it picks up the dependency. You can then
import `loremipsum._` in your Scala source and call `LoremIpsum.generate` from
your code. To try it interactively, run `sbt console` from the project root:

```scala
import loremipsum._
println(LoremIpsum.generate(42*6).map(_.text()).mkString("\n\n"))
```

Using ammonite `amm` :
```scala
import $ivy.`fr.janalyse::lorem-ipsum:1.0.7`
import loremipsum._
val story = LoremIpsum.generate(42*6,true).map(_.text()).mkString("\n\n")
println(story)
```

[mavenImg]: https://img.shields.io/maven-central/v/fr.janalyse/lorem-ipsum_3.svg
[mavenLink]: https://search.maven.org/#search%7Cga%7C1%7Cfr.janalyse.lorem-ipsum

[licenseImg]: https://img.shields.io/github/license/dacr/lorem-ipsum.svg
[licenseLink]: LICENSE
