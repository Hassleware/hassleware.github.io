Data under management aka Msg and model
Definded Communication Channels aka the update and the views way of showing how to interact
Response Screen Protocol aka the views interpretation of the model

>_

import Browser
import Html exposing (Html, Attribute, div, input, text)
import Html.Attributes exposing (..)
import Html.Events exposing (onInput)

--mmvu--
main = Browser.sandbox {init=init, update=update, view=view}

--model
type alias Model =
    {content:String}

init : Model
init = {content=""}

--message
type Msg =
    Change String

--view
view : Model -> Html Msg
view model =
  div []
    [ input [ placeholder "Text to reverse", value model.content, onInput Change ] []
    , div [] [ text (String.reverse model.content) ]
    , div [] [ text (model.content |> String.length |> String.fromInt)]
    ]

--update
update : Msg -> Model -> Model
update msg model =
    case msg of
        Change newContent ->
            { model | content = newContent }


>_
