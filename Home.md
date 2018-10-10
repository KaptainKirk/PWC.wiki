Welcome to the PWC wiki!

Here we implement the native **HTML Help Workshop** to create useful help files for PWC. This is the standard Windows help dialog one sees when they ask for help. 

We convert standard (Word) files to HTML by saving it in Word as .HTML web page. Next, use HTML Help Workshop to assemble these individual pages (sections), with the appropriate tags/attributes. Then we combine into a .chm help file which has tagged sections. 

In Visual Studio code, we reference the named sections and associate it with the correct event that indicates where the user is when they launch help. We want to make sure multiple help screens are not launched (TBD).

Finally when we compile and package the executable, we want to be able to incorporate and/or reference the help file that will come from an agency website where it is hosted. This gets around the potential problem of having 'suspect' .chm help files stripped or flagged by the virus scanners. The ideal mechanism or process is TBD.

