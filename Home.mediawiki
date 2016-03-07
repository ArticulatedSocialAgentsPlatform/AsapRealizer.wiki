
Try pandoc!

pandoc --from mediawiki --to markdown_github

  from

to

The Articulated Social Agents Platform
--------------------------------------

The Articulated Social Agents Platform (Asap) provides a collection of software modules for social robots and virtual humans jointly developed by the [Sociable Agents group] (SOA) in Bielefeld and the [Human Media Interaction group](HMI) in Twente. In addition to a collection of tools, we also provide the means (through middleware, architecture concepts and shared build and deployment strategies) to compose virtual human or robot applications in which the tools are embedded. Asap embeds the SAIBA architecture for behavior realization (left side of the figure) and enhances it with two essential features for fast and fluent virtual human behavior: a close bi-directional coordination between input processing and output generation, and incremental processing of both input and output.

[Image(asap\_arch.png, align=center)]

### Citing the Articulated Social Agents Platform:

S. Kopp, H. van Welbergen, R. Yaghoubzadeh and H. Buschmeier, *An architecture for fluid real-time conversational agents: integrating incremental output generation and input processing* (2013), in: Journal on Multimodal User Interfaces

### Example Interactions and Applications

    #html
    <iframe width="480" height="360"
    src="http://www.youtube.com/embed/2ySVuE_Lwl4">
    </iframe>

### Provided components

General:

-   [HmiBuild]: The build system jointly developed by HMI and SOA
-   SoaScript: The package/build tool of AG SOA
-   [Ipaaca]: Middleware that implements David Schlangen's Incremental Unit architecture in a distributed fashion (over different computers and programming languages)
-   ContinuousIntegration: Continuous integration and daily builds

Behavior Realization:

-   AsapRealizer: A BML Realizer (=behavior generator) for incremental, fluent, multimodal interaction with a virtual human or robot.
-   [1]: A generic testing framework for BML realizers, developed jointly with [2], [3] and [4].
-   [5]: A flexible and extendable implementation for a Java [BML 1.0] parser/analyzer.

Behavior Planning:

-   [6]: A simple but powerful library for specifying dialogue rules for dialogue systems, that uses XML-templates to describe the preconditions, effects and BML behaviors of these rules.

Computer Animation and Rendering:

-   HmiRenderEnviroment: A Java-based render and animation environment
-   HmiPhysics: The Java-based physical simulation framework, aimed at skeleton animation for virtual humans
-   HmiAnimation: the animationframework used (by default) in AsapRealizer
-   OgreRenderEnvironment: the Ogre render environment used to steer e.g. Billie

  [Sociable Agents group]: http://www.techfak.uni-bielefeld.de/ags/soa/ "wikilink"
  [Human Media Interaction group]: http://hmi.ewi.utwente.nl/ "wikilink"
  [Image(asap\_arch.png, align=center)]: Image(asap_arch.png,_align=center) "wikilink"
  [HmiBuild]: BuildSystem "wikilink"
  [Ipaaca]: Ipaaca "wikilink"
  [1]: http://sourceforge.net/projects/realizertester/%7CBMLRealizerTester
  [2]: http://ict.usc.edu/%7CUSC/ICT
  [3]: http://www.dfki.de/%7CDFKI
  [4]: http://aiweb.techfak.uni-bielefeld.de/%7CAI
  [5]: https://github.com/saiba/OpenBMLParser/wiki%7COpenBMLParser
  [BML 1.0]: http://www.mindmakers.org/projects/bml-1-0/wiki/Wiki "wikilink"
  [6]: http://sourceforge.net/p/hmiflipper/%7CFlipper

pandoc 1.16.0.2

© 2013–2015 John MacFarlane
