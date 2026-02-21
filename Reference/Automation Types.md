# Automation types

HSL supports the following subset of the automation types:

| HSL data type | Automation type | Description |
| --- | --- | --- |
| ``` variable ``` | VT\_UI1 | Unsigned char (Byte) |
| ``` variable ``` | VT\_I2 | Signed 8-bit integer |
| ``` variable ``` | VT\_I4 | Signed 32-bit integer |
| ``` variable ``` | VT\_R4 | 4-byte floating point |
| ``` variable ``` | VT\_R8 | 8-byte floating point |
| ``` variable ``` | VT\_INT | Signed machine integer |
| ``` variable ``` | VT\_DATE | A value denoting a date and time. Dates are represented as double-precision numbers, where midnight, January 1, 1900 is 2.0, January 2, 1900 is 3.0, and so on. |
| ``` variable ``` | VT\_BOOL | True=-1, False=0 |
| ``` variable, string ``` | VT\_BSTR | Binary string |
| ``` variable ``` | VT\_DECIMAL | 16-byte fixed point (converts to VT\_R8) |
| ``` object ``` | VT\_DISPATCH | IDispatch\*, a pointer to an object |
| ``` object ``` | VT\_UNKNOWN | IUnknown\*, a pointer to an object that implements the IUnknown (IEnumXXXX) interface |
| ``` variable ``` | VT\_USERDEFINED | User-defined type, enums only |
| ``` variable ``` | VT\_BYREF | VT\_UI1 | Unsigned char (Byte) |
| ``` variable ``` | VT\_BYREF | VT\_I2 | Signed 8-bit integer |
| ``` variable ``` | VT\_BYREF | VT\_I4 | Signed 32-bit integer |
| ``` variable ``` | VT\_BYREF | VT\_R4 | 4-byte floating point |
| ``` variable ``` | VT\_BYREF | VT\_R8 | 8-byte floating point |
| ``` variable ``` | VT\_BYREF | VT\_INT | Signed machine integer |
| ``` variable ``` | VT\_BYREF | VT\_DATE | A pointer to a value denoting a date and time. Dates are represented as double-precision numbers, where midnight, January 1, 1900 is 2.0, January 2, 1900 is 3.0, and so on. |
| ``` variable ``` | VT\_BYREF | VT\_BOOL | True=-1, False=0 |
| ``` variable, string ``` | VT\_BYREF | VT\_BSTR | Binary string |
| ``` variable ``` | VT\_BYREF | VT\_DECIMAL | 16-byte fixed point (converts to VT\_R8) |
| ``` object ``` | VT\_BYREF | VT\_DISPATCH | IDispatch\*\*, a pointer to an object |
| ``` object ``` | VT\_BYREF | VT\_UNKNOWN | IUnknown\*\*, a pointer to an object that implements the IUnknown (IEnumXXXX) interface |
| ``` variable ``` | VT\_BYREF | VT\_VARIANT | VARIANT \*, a pointer to another VARIANT |
| ``` variable[] ``` | VT\_ARRAY | VT\_UI1 | SAFEARRAY\*, an array of data type VT\_UI1 |
| ``` variable[] ``` | VT\_ARRAY | VT\_I2 | SAFEARRAY\*, an array of data type VT\_I2 |
| ``` variable[] ``` | VT\_ARRAY | VT\_I4 | SAFEARRAY\*, an array of data type VT\_I4 |
| ``` variable[] ``` | VT\_ARRAY | VT\_R4 | SAFEARRAY\*, an array of data type VT\_R4 |
| ``` variable[] ``` | VT\_ARRAY | VT\_R8 | SAFEARRAY\*, an array of data type VT\_R8 |
| ``` variable[] ``` | VT\_ARRAY | VT\_INT | SAFEARRAY\*, an array of data type VT\_INT |
| ``` variable[] ``` | VT\_ARRAY | VT\_DATE | SAFEARRAY\*, an array of data type VT\_DATE |
| ``` variable[] ``` | VT\_ARRAY | VT\_BOOL | SAFEARRAY\*, an array of data type VT\_BOOL |
| ``` variable[], string[] ``` | VT\_ARRAY | VT\_BSTR | SAFEARRAY\*, an array of data type VT\_BSTR |
| ``` variable[] ``` | VT\_ARRAY | VT\_DECIMAL | SAFEARRAY\*, an array of data type VT\_DECIMAL |
| ``` object[] ``` | VT\_ARRAY | VT\_DISPATCH | SAFEARRAY\*, an array of data type VT\_DISPATCH |
| ``` variable[], object[] ``` | VT\_ARRAY | VT\_VARIANT | SAFEARRAY\*, an array of data type VT\_VARIANT |
| ``` variable[], object[] ``` | VT\_ARRAY | VT\_BYREF | SAFEARRAY\*\*, a pointer to an array |