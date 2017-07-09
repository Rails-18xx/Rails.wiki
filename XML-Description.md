# XML description

To modify or create XML files for the Rails project you don't need a in depth knowledge of software programming. Here you can get some hints for your work.

First some links (hardly needed, just for those who are curious)

    What is XML? XML on Wikipedia
    The whole description of the XML language by the W3C: Extensible Markup Language (XML) 1.0 (Fifth Edition) 

Humans can read, understand and modify XML-files.

    Read: The simplest way to have a look to a XML-file is to open it with your webbrowser.
    Understand: Since we are able to read we just need to understand the few tags used by Rails
    Modify: There are several ways to modify a XML-file. Any editor will do the job. (e.g. Notepad++) 

So lets have a closer look to a snippet from a file Tiles.xml:

	        <!--    Yellow Tiles -->
	        <Tile id="3">
	                <Attributes quantity="2"/>
	        </Tile>
	        <Tile id="5">
	                <Attributes quantity="2"/>
	                <Upgrade id="12,14,15,205,206"/>
	        </Tile>

We recognize that in a XML document we have elements, the boundaries of which are either delimited by start-tags and end-tags, or, for empty elements, by an empty-element tag.

    The tag "Tile" has a start-tag and end-tag. (<Tile ..> </Tile>)
    The tag "Upgrade" is an empty-element tag.
    The tag starting with <!-- contains a description, that is not processed, but adds a better readability for humans. 