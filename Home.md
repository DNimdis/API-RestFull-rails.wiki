
Consulta   de   todas   las   propiedad   ( GET/properties)

Url: https://nestor-restapi.herokuapp.com/api/v1/property/
Metodo: GET

Salida:
{
    "properties": [
        {
            "id": 1,
            "tipo": "house",
            "title": "posman necesita realizar el insert",
            "address": "col.miguel hidalgo num.2 mpio. Tonala chiapas.",
            "zicpcode": "55522",
            "country": "mx",
            "notes": "primer insert REST",
            "created_at": "2017-10-22T11:07:59.966Z",
            "updated_at": "2017-10-22T11:07:59.966Z"
        }
    ]
}

Alta   de   una   propiedad   ( POST /properties)

Url: https://nestor-restapi.herokuapp.com/api/v1/property
Metodo: POST

Salida:
{
    "properties": [
        {
            "id": 1,
            "tipo": "house",
            "title": "posman necesita realizar el insert",
            "address": "col.miguel hidalgo num.2 mpio. Tonala chiapas.",
            "zicpcode": "55522",
            "country": "mx",
            "notes": "primer insert REST",
            "created_at": "2017-10-22T11:07:59.966Z",
            "updated_at": "2017-10-22T11:07:59.966Z"
        }
    ]
}

Entrada:

data={ "tipo":"house" , "title": "posman necesita realizar el insert", "address": "col.miguel hidalgo num.2 mpio. Tonala chiapas.", "zicpcode":"55522", "country":"mx", "notes":"primer insert REST"}

Consulta   de   una   sola   propiedad   ( GET /properties/:id)

Url: https://nestor-restapi.herokuapp.com/api/v1/property/
Metodo: GET

Salida:
{
    "properties": [
        {
            "id": 1,
            "tipo": "house",
            "title": "posman necesita realizar el insert",
            "address": "col.miguel hidalgo num.2 mpio. Tonala chiapas.",
            "zicpcode": "55522",
            "country": "mx",
            "notes": "primer insert REST",
            "created_at": "2017-10-22T11:07:59.966Z",
            "updated_at": "2017-10-22T11:07:59.966Z"
        }
    ]
}
Entrada:
/:id  /1

Modificación   de   una   propiedad   ( PATCH properties/:id)

Url: https://nestor-restapi.herokuapp.com/api/v1/property/
Metodo: PUT/ PATCH

Salida:
{
    "id": 1,
    "tipo": "house",
    "title": "posman necesita realizar el insert",
    "address": "col.miguel hidalgo num.2 mpio. Tonala chiapas.",
    "zicpcode": "55522",
    "country": "mx",
    "notes": "hola",
    "created_at": "2017-10-22T11:07:59.966Z",
    "updated_at": "2017-10-22T11:36:27.490Z"
}
Entrada:
/:id  /1

?data={ "tipo":"house" , "title": "posman necesita realizar el insert", "address": "col.miguel hidalgo num.2 mpio. Tonala chiapas.", "zicpcode":"55522", "country":"mx", "notes":"hola"}





Eliminación   de   una   propiedad   ( DELETE properties/:id)

Url: https://nestor-restapi.herokuapp.com/api/v1/property/2
Metodo: DELETE

Salida:
{
    "message": "La propiedad fue elimina con exito."
}
Entrada:
/:id  /2



