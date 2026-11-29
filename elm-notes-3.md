Model is the states of the app
view is the state to screen function affecting what is shown to the user
update is the input to state function affecting the model


Buttons example

>__

import Browser
import Html exposing (Html, button, div, text)
import Html.Events exposing (onClick)

main =
  Browser.sandbox { init = init, update = update, view = view }

--init
type alias Model = Int
init : Model
init = 0

--message
type Msg = Inc | Dec | Res | IncTen

--model
update : Msg -> Model -> Model
update msg model =
  case msg of
    Inc ->
      model + 1
    Dec ->
      model - 1
    Res ->
      0
    IncTen ->
      model + 10

--view
view : Model -> Html Msg
view model =
  div []
    [
    button [ onClick Inc ] [ text "+" ]
    , div [] [ text (String.fromInt model) ]
    , button [ onClick Dec ] [ text "-" ]
    , button [ onClick Res ] [ text "Reset" ]
    , button [ onClick IncTen ] [ text "+ 10" ]
    ]






>__

        , button [ onClick Deca ] [ text "x10" ]
        , button [ onClick None ] [ text "x1" ]
