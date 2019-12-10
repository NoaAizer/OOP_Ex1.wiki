 This class is an implemention of functions interface.<br />
  It's consistong of a collection (Array List in our project) of functions.<br />
  The class have an array of colors, in which it will draw the functions.<br />
   The functions-<br />
It implements all the functions of a collection (size, isEmpty, contains, Iterator, both toArray functions, add, remove, contiansAll,addAll,removeAll,retainAll,clear)<br />
   Constructors:<br />
A default constructor that creates an empty new collection<br />
initFromFile- init a new collection of functions from a given file name. IOException if the file does not exists of unreadable (wrong format) <br />
saveToFile- write to a given file name. IOException if the file is not writable <br />
drawFunctions (that gets all the parameters: wodth, height, rx, ry, resolution)- draws all the functions in the collection in a GUI window using the given parameters for the GUI window and the range & resolution. <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; width- the width of the window, in pixels<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; height - the height of the window, in pixels<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; rx - the range of the horizontal axis<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ry - the range of the vertical axis<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; resolution - the number of samples with in rx: the X_step = rx/resulution<br />
 
drawFunctions (that reads from a Json file, using Gson)- draws all the functions in the collection in a GUI window using the given JSON file (the file with all the parameters for the GUI window). 
 * Note: if the file is not readable or in wrong format, the functions should use default values. <br />
  