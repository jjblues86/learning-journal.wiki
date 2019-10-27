# Duckett: JavaScript & jQuery, Pages 43 - 69.
- Javascript is use to change how a web page behaves, adding interactivity.
- Statement in Javascript are scripts which is a series of instructions a computer follow step-by-step.
Below is an example of a javascript statement:

```
var FirstName = 'Jerome';
   var LastName = 'Joof';
   var answer;
   
  if(FirstName == 'Jerome'){
    answer = 'Jerome is a male';
} else if (LastName != 'Joof') {
    answer = 'You got the last name wrong';
} else if (FirstName == 'Jerome' && LastName == 'Joof'){
    answer = 'You got it right!';
} else if (FirstName != 'Jerome' || LastName != 'Joof')
     answer = 'Please try again!';
}
```