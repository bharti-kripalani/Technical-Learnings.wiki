Java has string class and it has a lot of functions. It lists the method and function that it will perform. Here is the list of string functions that you can utilize as per different use-cases:

1. String S = new String("This is a new is language");
1. S.charAt(0); //Finds the character as location 0
1. S.compareTo(S1); //It will compare the strings S and S1
1. S.concat(S); //It will concat the string S to itself. 
1. If S = "xyz", then concat will result into xyzxyz
1. S.contains("new"); //It will find out if the string S contains substring "new"
1. S.contentEquals("This is new"); //It will find out if String S is equal to the inputted string. 
1. S.endsWith("uage"); //It will find out if the String S ends with 'uage'
1. S.equals(S); //Will compare 2 strings. 
1. S.getClass().getName();
1. S.hashCode(); //It will compute the hashcode of the string
1. S.indexOf('T'); //It will find the index of character 'T'
1. S.indexOf("This"); //It will find the index of String "this"
1. S.indexOf("s", 4); //It will find location of character s from location 4.
1. S.indexOf("is", 10); //It will find location of string 'is' starting from location 10.
1. S.isEmpty(); //It find out if the string is empty or not
1. S.lastIndexOf(s); //Will find the location of character s starting from end of string.
1. S.lastIndexOf("is"); //Will find the location of string 'is' starting from end of string.
1. S.lastIndexOf(s, 10);
1. S.lastIndexOf("is",10);
1. S.length(); //Find the length of the string
1. S.replace(s, e); //It will replace character s with e in the string
1. S.replace("new", "old"); //It will replace occurence of string new to old.
1. S.replaceAll("is", "was"); //Will replace all
1. S.replaceFirst("is", "was"); //Will only replace First occurence of string 'is'
1. S.substring(10); //Find a substring from character 10
1. S.substring(10, 16); //Find a substring from character 10 to 16
1. S.toLowerCase(); //Converts all characters to lowercase
1. S.toUpperCase(); //Converts all characters to uppercase
1. S.trim(); //Trims the leading and trailing whitespaces;
1. S.copyValueOf(c); //Creates a copy of string
1. S.copyValueOf(c, 0, 5); //Creates a copy of string from character 0 to 5


### How to convert a string to a character array:

***
* char[] c = new char[20];
* c = S.toCharArray(); //Converts a string to a character array 
***

### How to get character from specific locations in the character array

***
* char[] destChar = new char[10];
* S.getChars(0, 10, destChar, 0); //It will get characters from location 0 to 10 into destination character array
***


