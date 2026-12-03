# ConfirmEmailChange200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**Token** | Pointer to **string** | Fresh short-lived JWT. Replace your stored token with this. | [optional] 
**RefreshToken** | Pointer to **string** | Fresh refresh token. Replace your stored refresh token with this. | [optional] 
**ExpiresIn** | Pointer to **int32** | Seconds until the new token expires. | [optional] 

## Methods

### NewConfirmEmailChange200Response

`func NewConfirmEmailChange200Response() *ConfirmEmailChange200Response`

NewConfirmEmailChange200Response instantiates a new ConfirmEmailChange200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConfirmEmailChange200ResponseWithDefaults

`func NewConfirmEmailChange200ResponseWithDefaults() *ConfirmEmailChange200Response`

NewConfirmEmailChange200ResponseWithDefaults instantiates a new ConfirmEmailChange200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *ConfirmEmailChange200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *ConfirmEmailChange200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *ConfirmEmailChange200Response) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *ConfirmEmailChange200Response) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetToken

`func (o *ConfirmEmailChange200Response) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *ConfirmEmailChange200Response) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *ConfirmEmailChange200Response) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *ConfirmEmailChange200Response) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetRefreshToken

`func (o *ConfirmEmailChange200Response) GetRefreshToken() string`

GetRefreshToken returns the RefreshToken field if non-nil, zero value otherwise.

### GetRefreshTokenOk

`func (o *ConfirmEmailChange200Response) GetRefreshTokenOk() (*string, bool)`

GetRefreshTokenOk returns a tuple with the RefreshToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshToken

`func (o *ConfirmEmailChange200Response) SetRefreshToken(v string)`

SetRefreshToken sets RefreshToken field to given value.

### HasRefreshToken

`func (o *ConfirmEmailChange200Response) HasRefreshToken() bool`

HasRefreshToken returns a boolean if a field has been set.

### GetExpiresIn

`func (o *ConfirmEmailChange200Response) GetExpiresIn() int32`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *ConfirmEmailChange200Response) GetExpiresInOk() (*int32, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *ConfirmEmailChange200Response) SetExpiresIn(v int32)`

SetExpiresIn sets ExpiresIn field to given value.

### HasExpiresIn

`func (o *ConfirmEmailChange200Response) HasExpiresIn() bool`

HasExpiresIn returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


