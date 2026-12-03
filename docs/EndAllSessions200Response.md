# EndAllSessions200Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Message** | Pointer to **string** |  | [optional] 
**Token** | Pointer to **string** | Fresh short-lived JWT for the calling session. | [optional] 
**RefreshToken** | Pointer to **string** | Fresh refresh token for the calling session. | [optional] 
**ExpiresIn** | Pointer to **int32** |  | [optional] 

## Methods

### NewEndAllSessions200Response

`func NewEndAllSessions200Response() *EndAllSessions200Response`

NewEndAllSessions200Response instantiates a new EndAllSessions200Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewEndAllSessions200ResponseWithDefaults

`func NewEndAllSessions200ResponseWithDefaults() *EndAllSessions200Response`

NewEndAllSessions200ResponseWithDefaults instantiates a new EndAllSessions200Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetMessage

`func (o *EndAllSessions200Response) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *EndAllSessions200Response) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *EndAllSessions200Response) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *EndAllSessions200Response) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetToken

`func (o *EndAllSessions200Response) GetToken() string`

GetToken returns the Token field if non-nil, zero value otherwise.

### GetTokenOk

`func (o *EndAllSessions200Response) GetTokenOk() (*string, bool)`

GetTokenOk returns a tuple with the Token field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetToken

`func (o *EndAllSessions200Response) SetToken(v string)`

SetToken sets Token field to given value.

### HasToken

`func (o *EndAllSessions200Response) HasToken() bool`

HasToken returns a boolean if a field has been set.

### GetRefreshToken

`func (o *EndAllSessions200Response) GetRefreshToken() string`

GetRefreshToken returns the RefreshToken field if non-nil, zero value otherwise.

### GetRefreshTokenOk

`func (o *EndAllSessions200Response) GetRefreshTokenOk() (*string, bool)`

GetRefreshTokenOk returns a tuple with the RefreshToken field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRefreshToken

`func (o *EndAllSessions200Response) SetRefreshToken(v string)`

SetRefreshToken sets RefreshToken field to given value.

### HasRefreshToken

`func (o *EndAllSessions200Response) HasRefreshToken() bool`

HasRefreshToken returns a boolean if a field has been set.

### GetExpiresIn

`func (o *EndAllSessions200Response) GetExpiresIn() int32`

GetExpiresIn returns the ExpiresIn field if non-nil, zero value otherwise.

### GetExpiresInOk

`func (o *EndAllSessions200Response) GetExpiresInOk() (*int32, bool)`

GetExpiresInOk returns a tuple with the ExpiresIn field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetExpiresIn

`func (o *EndAllSessions200Response) SetExpiresIn(v int32)`

SetExpiresIn sets ExpiresIn field to given value.

### HasExpiresIn

`func (o *EndAllSessions200Response) HasExpiresIn() bool`

HasExpiresIn returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


