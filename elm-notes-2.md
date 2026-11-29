on Elms terminal you can just do calculations like 1 + 1 and 2 will come out.
it all works like a calculator.

"butter" ++ "fly"
"butterfly"

function is defeined like
greet name =
    "Hello " ++ name ++ "!"

greet "Alice" > "Hello Alice!"
greet is the function name

madlib function:

madlib animal adjective =
    "The ostentatious " ++ animal ++ " wears " ++ adjective ++ " shorts"

calling it :
madlib ("butter" ++ "fly") "metallic"  seems like we use paranthesis to confrim the primitive type entering.

again, all about confidence.

if statements:

greet name ==
|   if name == "Abraham Lincoln" then
|       "Greetings Abe"
|   else
|       "hEY"


Alice Bob Chuck

List.isEmpty names
.length
.reverse
.sort
.map operationfunc list

Tuples ()
records {} .first .last .[key]


field access function:

john  = { first = "John", last = "Hobson", age = 81}
.last john > "Hobson"
List.map .last [john, john, john]


{john | last = "Adams"} will update the last name of this fellers record because the record is called it


updating a record as a function looks like this:

celebrateBday person =
    { person | age = person.age + 1 }

celebrateBday john

