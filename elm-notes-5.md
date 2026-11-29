Forms my god.

import Browser
import Html exposing (..)
import Html.Attributes exposing (..)
import Html.Events exposing (onInput)
import String
import Char exposing (isDigit, isUpper, isLower)

--mmvu
main = Browser.sandbox {init=init, update=update, view=view}

--model
type alias Model =
    {
        name:String,
        password:String,
        passwordAgain:String
    }
init:Model
init= Model "" "" ""

--msg
type Msg =
    Name String | Password String | PasswordAgain String


--view
view:Model -> Html Msg
view model =
    div [] [
        viewInput "text" "Name" model.name Name,
        viewInput "password" "Password" model.password Password,
        viewInput "password" "Re-enter Password" model.passwordAgain PasswordAgain,
        viewValidation model
    ]

viewInput:String -> String -> String -> (String -> msg) -> Html msg
viewInput t p v toMsg =
    input [type_ t, placeholder p, value v, onInput toMsg] []

viewValidation:Model -> Html msg
viewValidation model =
    if model.password == model.passwordAgain then
        if model.password.length > 8 then
            if String.any isUpper model.password then
                if String.any isLower model.password then
                    if String.any isDigit model.password then
                        div [style "color" "green"] [text "Ok"]
                    else
                        div [style "color" "red"] [text "Passwords need a digit"]
                else
                    div [style "color" "red"] [text "Passwords need a lower and upper case character"]
            else
                div [style "color" "red"] [text "Passwords need an upper and lowercase character"]
        else
            div [style "color" "red"] [text "Passwords need at least 8 characters"]
    else
        div [style "color" "red"] [text "Passwords don't match"]

--update
update:Msg -> Model -> Model
update msg model =
    case msg of
        Name name ->
            {model | name = name}
        Password pass ->
            {model | password = pass}
        PasswordAgain pass ->
            {model | passwordAgain = pass}
