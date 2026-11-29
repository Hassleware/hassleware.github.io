import Browser looks important
import Html exposing Html button div text looks important
import Html.Events exposing (onClick) looks like we gotta import events

main =
    Browser.sandbox { init = 0, update = update, view = view } seems like we have 3 arity sandbox

type Msg = Increment | Decrement we created a type that is an enum

update msg model =  seems like we created a function that has msg as the first param and model as second, we dont know what either is yet
    case msg of
        Increment ->
            model + 1

        Decrement ->
            model - 1

view model = okay we see model is of type view
    div [] looks like we say view types get defined html and js through elms imported structures
        [ button [ onClick Decrement ] [ text "-" ]
        , div [] [ text (String.fromInt model) ]
        , button [ onClick Increment ] [ text "+" ]
        ]

we say div and then theres a button which onclick calls upon the value Decrement which seems
like it goes to the type Msg and is of the two now confirmed Decrement, as its an event
looks for updates involving msg and models, therefore we see view model and the fact msg was changed it goes and automatically does update msg model. which increases the views text (String.fromInt model)

 No runtime errors in practice, friendly error messaging, reliable refactoring and auto enforced semantic versioning for all Elm packages.

 Elm provides confidence.

