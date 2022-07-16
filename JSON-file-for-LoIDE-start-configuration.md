# Configurations

**Title:** Configurations

| Type                      | `object`                                                |
| ------------------------- | ------------------------------------------------------- |
| **Additional properties** | [[Not allowed]](# "Additional Properties not allowed.") |

**Description:** LoIDE configurations

| Property                   | Pattern | Type   | Deprecated | Definition | Title/Description          |
| -------------------------- | ------- | ------ | ---------- | ---------- | -------------------------- |
| - [loide_url](#loide_url ) | No      | string | No         | -          | LoIDE URL                  |
| + [max_age](#max_age )     | No      | number | No         | -          | HSTS max age               |
| + [port](#port )           | No      | object | No         | -          | Ports configuration object |
| - [path](#path )           | No      | object | No         | -          | Paths configuration object |

## <a name="loide_url"></a>1. [Optional] Property `Configurations > loide_url`

**Title:** LoIDE URL

| Type | `string` |
| ---- | -------- |

**Description:** This is the URL where the application can be reached

## <a name="max_age"></a>2. [Required] Property `Configurations > max_age`

**Title:** HSTS max age

| Type | `number` |
| ---- | -------- |

**Description:** This property specifies HTTP Strict Transport Security max age.

| Restrictions |        |
| ------------ | ------ |
| **Minimum**  | &ge; 0 |

## <a name="port"></a>3. [Required] Property `Configurations > port`

**Title:** Ports configuration object

| Type                      | `object`                                                |
| ------------------------- | ------------------------------------------------------- |
| **Additional properties** | [[Not allowed]](# "Additional Properties not allowed.") |

**Description:** This object contains information about ports to be used for the various supported protocols.

| Property                | Pattern | Type   | Deprecated | Definition | Title/Description |
| ----------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| + [http](#port_http )   | No      | number | No         | -          | HTTP port         |
| - [https](#port_https ) | No      | number | No         | -          | HTTPS port        |

### <a name="port_http"></a>3.1. [Required] Property `Configurations > port > http`

**Title:** HTTP port

| Type | `number` |
| ---- | -------- |

**Description:** This property specifies the port to use for HTTP connections.

| Restrictions |            |
| ------------ | ---------- |
| **Minimum**  | &ge; 0     |
| **Maximum**  | &le; 65535 |

### <a name="port_https"></a>3.2. [Optional] Property `Configurations > port > https`

**Title:** HTTPS port

| Type | `number` |
| ---- | -------- |

**Description:** This property specifies the port to use for HTTPS connections.

| Restrictions |            |
| ------------ | ---------- |
| **Minimum**  | &ge; 0     |
| **Maximum**  | &le; 65535 |

## <a name="path"></a>4. [Optional] Property `Configurations > path`

**Title:** Paths configuration object

| Type                      | `object`                                                |
| ------------------------- | ------------------------------------------------------- |
| **Additional properties** | [[Not allowed]](# "Additional Properties not allowed.") |

**Description:** This object contains information about paths to be used for the various configurations.

| Property              | Pattern | Type   | Deprecated | Definition | Title/Description |
| --------------------- | ------- | ------ | ---------- | ---------- | ----------------- |
| + [key](#path_key )   | No      | string | No         | -          | HTTPS key         |
| + [cert](#path_cert ) | No      | string | No         | -          | HTTPS certificate |

### <a name="path_key"></a>4.1. [Required] Property `Configurations > path > key`

**Title:** HTTPS key

| Type | `string` |
| ---- | -------- |

**Description:** This property specifies the path for the HTTPS key.

### <a name="path_cert"></a>4.2. [Required] Property `Configurations > path > cert`

**Title:** HTTPS certificate

| Type | `string` |
| ---- | -------- |

**Description:** This property specifies the path for the HTTPS certificate.

----------------------------------------------------------------------------------------------------------------------------
Generated using [json-schema-for-humans](https://github.com/coveooss/json-schema-for-humans)
