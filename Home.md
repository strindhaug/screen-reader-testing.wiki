These are a collection of pages testing the two screen readers I have access to; TalkBack (shortened TB) on Android and VoiceOver (shortened VO) on MacOS. If you can use and have access to other major screen readers, please make a pull request with your findings.

The wiki contains both test cases (as level 3 headings) and below these a list of what I consider acceptable ways that a screen reader can read them. Paragraphs in between are comments. I will add some noteable examples of unacceptable or just weird ways the screen readers read the test cases in block quotes.

When writing how a screen reader reads out a test case I will spell out everything the screen reader reads with words or phonetic spellings.
Any symbols used in the quotes are not pronounced, they are only there to indicate how the screen reader reads it. 

Words that is read out without any indication of pause in-between as if it's a compound word is either written all one word like so

> onehoundred and fifty kilograms

or (especially with numbers that tend to become long and hard to read) i will break these up visually with a hyphen.

> one-houndred and fifty kilo-grams

These are just there to make the words easier to read and indicate a compound pronunciation just like writing it all one word.
I'm not terriby consisten here, it mostly depends on how hard it is to read without the hyphens and the language. Since Norwegian spell all compound words as one word, we're more used to reading it like that so in the Norwegian examples I mostly use hyphens between large numbers.

If I need to indicate a specific sound of a non-word or a weird pronounciation of a real word; I will use a loose phonetic spelling within a pair of forward slashes. This is the convention of IPA for loose transcriptions; but I will not generally use IPA symbols besides colon to indicate length; I will generally follow the basic spelling conventions (i.e. not including all the exceptions such as silent letters etc.) within the slash brackets. If I ever need to use more specific sounds I will use a relatively loose actual IPA transcribtion within square brackets for this.

I haven't found a way to indicate what (human) language is used on the page, and since GitHub is written in English you might need to force your screen reader to use Norwegian when viewing the test cases.

I will semi regularly make a copy of the test cases and filter out everything except the test cases and put them as markdown files in the repo for easier testing.

If you have tested these tests in a sceen reader, please fork this repo, make a new file named after the screen reader and version number (if available) and put it in the results directory and make a PR for it.