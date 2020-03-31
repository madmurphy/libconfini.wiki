_Be conservative in what you do, be liberal in what you accept from others._

— [Postel's law][1]

Comparing TOML and INI is not straightforward. The first is a unique standard, the second is a federation of dialects. All INI dialects however are well defined (every INI file is parsed by some application, and by studying a parser's source code it is [possible to deduce its rules][2]), and, if one looks closely, the number of INI dialects actually used in the wild is not infinite. **libconfini** tries to acknowledge, catalogue and extend many of them, so that what was once an informal standard becomes a flexible standard engraved by years of common habits. In referring to “the INI format” this document implicitly refers to that fluid format that **libconfini** is able to parse.

Although it claims to be a human-friendly language, TOML constitutes a step back into something more robotic and primitive if compared to INI files and **libconfini**'s approach.

Some of TOML's problem are shared with JSON, which is a problematic format outside the ECMAScript realm. Other are instead problems that TOML has created on its own. The reasons why this document addresses TOML and not, for example, JSON or YAML are two. The first obvious reason is that TOML's syntax is so similar to INI that it is useful to draw a line in front of other formats' problematic design and explain why INI is something else. The other reason is that while other formats like YAML modestly define themselves as “official subsets” of JSON (which is not a configuration file format), TOML claims to be a “minimal configuration file format” – despite being just another, definitely not minimal, JSON preprocessor… _with dates_.

TOML syntax is fully defined at [https://github.com/TOML-lang/TOML][3] (at the time of writing its current revision is [r713.83cc3b7][4]). The following paragraphs explain why you might want to avoid TOML for your next configuration file in a C or a C++ application.

Writing a harsh critique of someone else's efforts is never a pleasant task. But it might be a necessary task when these efforts go in the wrong direction. It is possible that at some point TOML designers will fix the issues listed below. If they will do so, they will finally end up re-inventing INI files.


## 1. Data types

A TOML document syntactically _defines_ data types. This means that writing `89` and writing `"89"` are two different things (the first is a number, the second is a string). And this also means that a compliant TOML parser _must_ respond to type changes in a TOML document. Today you write `"89"`, your application receives a string and everything goes well, but tomorrow you write `89` and your application _must_ receive a number…

…and crash.

Of course no application would let anyone do that. Any senseful application using TOML for its configuration will be either tolerant towards improper data types, or will be obstinate and refuse type changes. In the first scenario you will have a non-compliant TOML parser (basically an INI parser), in the second scenario you will have a parser slightly more stupid than an INI parser and still non-compliant (it does not allow a TOML document to define a data type). The question is then: why giving the configuration file the power to speak about data types when at the end of the day it does not have this power (the application does)? The whole thing sounds like “You decide. No, wait, I decide.”

In INI files everything is _a castable string_. It means that an application always receives a string, and such string is always able to produce a boolean, a number, a simple string, or _an array of castable strings_, without generating errors. But the application decides what to pick up and how to react to it, not the configuration file. If you want to tell the human about it, write it in a comment, but don't give the configuration file the illusion of a power it does not possess.


## 2. Quotes in values

There is also a deeper issue with data types. Imagine the following configuration file:

```
[server]
country = "USA"
```

The key above is not required to be a string, is required to be _a country name_. Writing

```
[server]
country = 1009
```

is not worse than writing

```
[server]
country = "Vacuum cleaner"
```

There is no award to gain in demanding that a value avoid a syntax that for some reason is reserved for numbers when it must not be a lot of other strings either. And it does not make much sense to create a “string data type” when a “country name data type” would be required.

Due to this, TOML syntax forces humans to incapsulate anything that is not a number, a boolean or a date in quotes, although humans do not need quotes for understanding that `poet` is not a boolean. As for the machines, that is not a hard task either.

```
[shakespeare]
birth = 1564
death = 1616

# invalid in TOML
job = poet
```

It is probably not a coincidence that one of the first things that [the Hjson project][5] did in order to create a dialect of JSON “easy for humans to read and write” was to remove the necessity of using quotes for declaring strings.

TOML's creator claims that unquoted strings are inherently ambiguous. We can try to imagine the following scenario,

```
version = "252"
```

where the quotes seem to suggest that also `"2.5.2"` (i.e. a string) would be a valid value for the `version` key. But do they? What about?

```
version = "1.2%3!4?5-6/7=8"
```

Would that be a valid version string? What other information does quoting `252` give except that “there could also be _something else_ than a simple number”?

Without a comment that explains exactly how to format the `version` key there is just no way to make it unambiguous, quotes or not.


```
# Any value is allowed here
version = 2.5.2
```

As in a language that has an extensible semantics, in INI files quotes serve the simple purpose of giving hints, expressing literalness, or removing _syntactic_ (not semantic) ambiguity when there is the risk of it, exactly like a human would do. For instance, an INI file would use quotes as the following example does, for indicating that the `#` character in `#fff000` does not mark a comment.

```
color = "#fff000"
```


## 3. Case sensitivity

TOML syntax is always case-sensitive, despite the fact that there are situations where a configuration file _must_ be case-insensitive (think of configuration files that map a FAT32 filesystem or HTML tags, for example). INI formats can be either case-sensitive or case-insensitive depending on the application's choice.


## 4. Unicode key names

TOML syntax forbids non-ASCII key names unless these are surrounded by quotes.

```
value in € = 345    # valid with libconfini but invalid in TOML
```

There is no apparent motivation behind of this rule, except that of conforming TOML to JSON, and probably a personal habit in dealing with the latter. But although JSON _does_ have a valid reason to do so because of the programming language it has been designed to work with (ECMAScript property names follow the same rule of identifiers), TOML's reason remains somewhat mysterious.


## 5. Square brackets

TOML forces arrays to be incapsulated within square brackets (exactly like section paths do), although humans do not need square brackets for recognizing that something is a list.

```
# not an array in TOML
wishes = apples, cars, elephants, chairs
```

Nested arrays are also not a valid reason for justifying square brackets, since in INI files it is already possible to nest arrays either by using different delimiters for each level,

```
wishes = \
    apples : oranges: lemons, \
    cars, \
    elephants : tigers, \
    chairs
```

or by recursively quoting.

```
wishes = \
    "apples oranges lemons" \
    cars \
    "elephants tigers" \
    chairs
```

But there is a more important reason why square brackets are a bad idea in a human-friendly configuration format: one-member arrays. There is no way to convince a human that something composed of only one member is a list (if you think differently, chances are that you are partly non-human). As friendly as they are, INI files behave accordingly, while TOML of course doesn't. Compare this (INI):

```
wishes = "I am fine"
```

with this (TOML):

```
wishes = [ "I am fine" ]
```

As in the C language, in INI files _a one-member array and a simple value are stored in the same way_. Of course you can declare a one-member array in INI files: just write a simple string.

Thanks to this, INI arrays do not constitute a syntactically distinct type and any string can be parsed as an array. If you have ever dealt with m4 macro arguments you will know the beauty of this.


## 6. Array delimiters

TOML forces arrays to be always comma-separated, although a human can recognize a list even when the separator is a mushroom.

```
[Super Mario]
wishes = jumping 🍄 sneaking into pipes 🍄 princess Peach 🍄 flying
coins = 39586235
```

**libconfini** does not allow mushrooms either – but for practical, not philosophical reasons (and the library is not human yet) – but you are free to choose any character within the ASCII range as array delimiter and change it as often as you wish. For instance, in an INI file where normally arrays are comma-separated you might decide that an IP address is also an array, but whose members are separated by dots instead of commas – and just because that is what an IP address actually is, and that might be what your application needs.


## 7. Mixed arrays

TOML encourages a nightmare for strongly typed languages like C and C++: mixed arrays. In short, after deciding that a configuration file must express strong types (and nevertheless still allowing `"Vacuum cleaner"` as a country name), TOML forces the client application to be able to mix them and display some kind of support for something that is natively not supported.

An array that mixes numbers, strings and other arrays is something a C or C++ application would escape from. Although it is possible to reach the same result also with INI, with both TOML and INI a mixed array can be just emulated, _never really implemented_ from the C perspective (we have left an example of it under `examples/miscellanea/toml-like.c`, and we would discourage anyone from doing it). The difference between INI and TOML? INI syntax has _the power to express_ a mixed array but does not require the client application to map it as such, TOML does.


## 8. Composite configuration files

TOML syntax forbids to populate a section in different steps (sections are named “tables” in TOML). The following example, understood by a human and an INI parser, would be forbidden in TOML:

```
[visitors]
list = karl, lisa, Andrew Smith, rick92

[host]
foo = bar

[visitors]          # invalid in TOML
checked = true      # invalid in TOML
```

Although this might seem like an insignificant detail, allowing to populate a configuration file in different steps can come very much in handy when dealing with the composition of several smaller configuration files.


## 9. Dates

This is probably the most mysterious part of TOML language. In INI files a value can be _interpreted_ as a boolean, a number, a string, an array, or whatever else you like (although in this last case **libconfini** will not help you). The situation is kind of similar in TOML (without the “whatever else you like” part), except that a value can also be _a date_.

There is something intriguing in all this. Even forgetting that an application might not need dates at all, why constraining something so particular and that can be formatted in so many different ways into a rigid primitive? Why not doing that for _a path_? Or _a username_? Or _an email address_? Or _a regular expression_? …Or _a country name_? These have all a more constraining semantics than dates.

In INI files a date is either a time stamp or a human-friendly string.

```
date = "Thu, 30 Aug 2012 12:31:00 GMT"
```


## 10. Incompatibility

By design TOML syntax is explicitly incompatible with about fourty years of configuration files.


## 11.  Empty key names

Although a human would have no idea of what it could possibly mean (and probably a machine would not do any better), TOML syntax explicitly allows (but discourages) to assign values to empty key names.

```
"" = "whatever"     # valid in TOML
'' = 'whatever'     # valid in TOML
= 'whatever'        # incoherently invalid in TOML
```


## 12. Immediacy

A configuration file is meant to be edited by a human – possibly someone who has only **Microsoft Notepad** as text editor and has never heard of TOML or INI before – and editing it should feel like a natural and welcomed thing to do, not like hacking a program source code, especially if this does not give any expressive advantage. If a person who has never heard of TOML sees the following configuration file,

```
# TOML

["bank"]
"ip" = "192.168.1.1"
"square root" = 15000

["client"]
"helloworld" = ["sunny"]
"foo" = "9234"
```

how is the person supposed to know that `"ip"` can be written also without quotes, but that is not the case of `"square root"`, as this contains spaces and keys containing spaces must be always quoted? or that the string `["sunny"]` is not a reference to a section name but is an array instead? or what data types a particular array can contain?

INI, on the other hand, encourages human-friendly comments for explaining what is not immediately visible.

```
# INI

[bank]
ip = 192.168.1.1
square root = 15000

[client]
helloworld = sunny  # it is possible to write a comma-separated list here
foo = 9234
```

You can write comments in TOML as well, of course. But the risk is is that they will end up being a list of things to avoid that have nothing to do with the application you are configuring, rather than suggestions of what is possible to do.

```
# TOML

["bank"]
"ip" = "192.168.1.1"    # you can remove the quotes from "ip" if you want
"square root" = 15000   # do not remove the quotes from "square root", TOML forbids it

["client"]
"helloworld" = ["sunny"]    # `["sunny"]` is not a section name
"foo" = "9234"  # do not remove the quotes from "9234", it is not a number
```


## 13. Genesis

Configuration file formats are born out of necessity, and different applications can have different requirements. There are cases where a configuration file differs substantially from the INI format. It is not rare in these situations that developers have ended up abandoning a widespread and solid configuration format such as INI only after realizing that they had no other choice and not without pain.

In this respect, the way **libconfini** was born is paradigmatic. It was born for an application – an editor – and that application had a very peculiar task: read different types of INI files written in the real world for GNU/Unix/Linux applications. What better scenario for creating a parser?

The genesis of TOML instead is quite different. Someone without a parser [decided that unquoted strings in INI files _are ugly_ and forbad them][6]. A lot of rules have then been added afterwards on paper, without really thinking of any real case usage and only keeping JSON as a reference point.

In the beginning it was still only a specification. Many people, enthusiastic to read finally _a specification of something somewhere_, started to create their own parser for the newborn language. And that was the moment when problems began to appear.

When you write a parser you might indeed begin to notice contradictions in an apparently unflawed rule, your code might start to become unnecessarily complex because of absurd edge cases, and you might realize that the language you are trying to parse is not that well designed after all.

And even if you do survive the process of writing a parser that is fully compliant with TOML ([some people don't][7]), you still have done only half of the job, that of writing a parser, without really thinking of any real case usage. It is still possible that you have completely wasted your time after all.

There are of course cases where TOML works just fine, and these are the cases where JSON would also work fine (although one has always to tolerate TOML's idea to introduce a syntax for dates). But where JSON works fine, also many other JSON dialects more human-friendly than TOML do.


## 14. Human-friendly vs. human-readable

“Human-friendly” and “human-readable” might sound as synonyms, but often they are not. Some texts can be very easy to read but hard to edit.

An inscription on the front of the Pantheon in Rome says “Marcus Agrippa, son of Lucius, made this building when consul for the third time”. This is a very human-readable text if you know a bit of Latin. But in order to edit it you would need a ladder, a chisel and the wish to ruin a millenary monument – please do not try to do it.

An emblematic example of this in file formats is JSON. Due to curly brackets, a systematic indentation and a strict syntax it is probably one of the most human-readable serialization formats. But exactly because of the same reasons it is not the most human-friendly one.

Similarly, if used with a syntax highlighter, the human-readability of TOML is comparable to that of INI. Its human-friendliness, instead, lies a few steps below.


## 15. Aesthetics

Appearence has its importance too. TOML's specification comes with the following example for illustrating the language:

```
# This is a TOML document.

title = "TOML Example"

[owner]
name = "Tom Preston-Werner"
dob = 1979-05-27T07:32:00-08:00 # First class dates

[database]
server = "192.168.1.1"
ports = [ 8001, 8001, 8002 ]
connection_max = 5000
enabled = true

[servers]

  # Indentation (tabs and/or spaces) is allowed but not required
  [servers.alpha]
  ip = "10.0.0.1"
  dc = "eqdc10"

  [servers.beta]
  ip = "10.0.0.2"
  dc = "eqdc10"

[clients]
data = [ ["gamma", "delta"], [1, 2] ]

# Line breaks are OK when inside arrays
hosts = [
  "alpha",
  "omega"
]
```

There are many ways of expressing exactly the same content using **libconfini**. The following is probably the most obvious one:

```
# examples/ini_files/toml-like.conf
#
# Relax, this is an INI document.
#

title = INI Example

[owner]
name = madmurphy
dob = "Sun, 27 May 1979 15:32:00 GMT"

[database]
server = 192.168.1.1    # you can parse an IP address as an array too! :-)
ports = 8001, 8001, 8002
connection_max = 5000
enabled

  # Indentation (tabs and/or spaces) is allowed but not required
  [servers.alpha]
  ip = 10.0.0.1
  dc = eqdc10

  [servers.beta]
  ip = 10.0.0.2
  dc = eqdc10

[clients]
data = gamma : delta, 1 : 2

hosts = alpha, omega
```

For a parsing example, please have a look at `examples/miscellanea/toml-like.c`.


External links
--------------

* [TOML Specification][3]
* [What is wrong with TOML?][8]


  [1]: https://en.wikipedia.org/wiki/Robustness_principle
  [2]: INI-formats
  [3]: https://github.com/TOML-lang/TOML
  [4]: https://github.com/toml-lang/toml/tree/83cc3b7662c925211a95226682108f7167f5c598
  [5]: http://hjson.org/
  [6]: https://github.com/toml-lang/toml/issues/411#issuecomment-219203431
  [7]: https://github.com/avakar/pytoml/issues/15#issuecomment-217739462
  [8]: https://hitchdev.com/strictyaml/why-not/toml/
