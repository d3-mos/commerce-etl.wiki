## General structure

```json
{
    "idCommerce": "int",
    "species":    {"1":"OXXO","2":"Inbursa", "3": "Sears","4":"Telcel", "5":"Sanborns" },
    "class":      {"A":"ACEPTA_PAGO", "B": "RETIRAR", "C": "AGREGA_FONDOS"},
    "address":    "varchar",
    "lat":        "double",
    "lng":        "double",
    "beforeId":   "varchar"
}
```

#### 1. Mapping plan to cat_emisores

```json
{
  "consecutivo":     "beforeId",
  "nom_sucursal":    "", 
  "estado":          "address part", 
  "ciudad_municipio":"address part", 
  "domicilio":       "address part"
}
```

#### 2. Mapping plan to cat_oxxo
```json
{
  "concatenado":      "beforeId",
  "cr_plaza":         "",
  "nombre_plaza":     "",
  "cr_tienda":        "",
  "nombretienda":     "",
  "empresa_pertenece":"",
  "num_contrato":     "",
  "calle":            "address part",
  "numero":           "address part",
  "entre_calles":     "",
  "codigo":           "address part",
  "franja_front":     "",
  "colonia":          "address part",
  "minicipio_dele":   "address part",
  "ciudad":           "address part",
  "estado":           "address part",
  "codigo_area":      "",
  "telefono":         "",
  "op_con_venta":     "",
  "latitud":          "lat",
  "longitud":         "lng",
  "dolares":          "",
  "segmento":         "",
  "fecha_apertura":   ""
}
```

#### 3. Mapping plan to cat_sanborns

```json
 {
  "no_sucursal":        "beforeId",
  "nom_sucursal":       "",
  "calle_y_numero":     "address part",
  "colonia":            "address part",
  "delegacion":         "address part",
  "localidad_municipio":"address part",
  "estado":             "address part",
  "cp":                 "address part",  
  "responsable":        "",
  "telefono":           ""
}
```

#### 4. Mapping plan to cat_sears

```json
{
  "no_tienda":"beforeId",
  "nombre":   "",
  "plaza":    "",
  "direccion":"address",
  "telefono": ""
}
```

#### 5. Mapping plan to cat_telcel
```json
{
  "id_corresponsal":"beforeId",
  "region":         "",
  "x":              "",
  "xx":             "",
  "nombre_cac":     "",
  "estado":         "address", 
  "ciudad":         "address", 
  "delegacion":     "address", 
  "colonia":        "address", 
  "calle":          "address", 
  "numero":         "address", 
  "cp":             "address",     
  "municipio":      "address", 
  "horario":        ""
}
```