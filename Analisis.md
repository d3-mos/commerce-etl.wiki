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
  consecutivo:     'int(11)', //beforeId
  nom_sucursal:    'varchar(50)', 
  estado:          'varchar(30)', //address 
  ciudad_municipio:'varchar(50)', //address
  domicilio:       'varchar(170)' //address
}
```

#### 2. Mapping plan to cat_oxxo
{
 concatenado:      'varchar(11)', //beforeId
 cr_plaza:         'varchar(5)',
 nombre_plaza:     'varchar(40)',
 cr_tienda:        'varchar(5)',
 nombretienda:     'varchar(40)',
 empresa_pertenece:'varchar(50)',
 num_contrato:     'int(11)',
 calle:            'varchar(70)',//address
 numero:           'varchar(30)',//address
 entre_calles:     'varchar(60)',
 codigo:           'int(11)',    //address
 franja_front:     'char(1)',
 colonia:          'varchar(60)',//address
 minicipio_dele:   'varchar(50)',//address
 ciudad:           'varchar(60)',//address
 estado:           'varchar(60)',//address
 codigo_area:      'int(11)',
 telefono:         'varchar(10)',
 op_con_venta:     'varchar(12)',
 latitud:          'double(12)',//lat
 longitud:         'double(12)',//lng
 dolares:          'varchar(7)',
 segmento:         'varchar(40)',
 fecha_apertura:   'date'  
}

#### 3. Mapping plan to cat_sanborns

```json
 {
  no_sucursal:        'int(11)',//beforeId
  nom_sucursal:       'varchar(20)',
  calle_y_numero:     'varchar(80)',//address
  colonia:            'varchar(30)',//address
  delegacion:         'varchar(30)',//address
  localidad_municipio:'varchar(60)',//address
  estado:             'varchar(15)',//address
  cp:                 'int(11)',    //address
  responsable:        'varchar(50)',
  telefono:           'varchar(40)',
}
```

#### 3. Mapping plan to cat_sears

```json
{
  no_tienda:'int(11)',//beforeId
  nombre:   'varchar(40)',
  plaza:    'varchar(80)',
  direccion:'varchar(70)', //address
  telefono: 'varchar(30)', 
}
```

### 4. Mapping plan to cat_telcel

```json
{
  id_corresponsal:'int(11)', //beforeId
  region:         'int(11)',
  x:              'int(11)',
  xx:             'varchar(6)',
  nombre_cac:     'varchar(50)',
  estado:         'varchar(20)',  //address
  ciudad:         'varchar(40)',  //address
  delegacion:     'varchar(20)',  //address
  colonia:        'varchar(60)',  //address
  calle:          'varchar(70)',  //address
  numero:         'varchar(65)',  //address
  cp:             'int(11)',      //address
  municipio:      'varchar(40)',  //address
  horario:        'varchar(65)',
}
```