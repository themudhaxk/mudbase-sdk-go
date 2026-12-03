# RegisterLocalUser429Response

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Error** | Pointer to **string** |  | [optional] 
**Code** | Pointer to **string** |  | [optional] 
**Details** | Pointer to [**ErrorDetails**](ErrorDetails.md) |  | [optional] 
**Timestamp** | Pointer to **time.Time** |  | [optional] 
**Path** | Pointer to **string** |  | [optional] 
**RequestId** | Pointer to **string** |  | [optional] 
**RetryAfter** | Pointer to **int32** |  | [optional] 

## Methods

### NewRegisterLocalUser429Response

`func NewRegisterLocalUser429Response() *RegisterLocalUser429Response`

NewRegisterLocalUser429Response instantiates a new RegisterLocalUser429Response object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRegisterLocalUser429ResponseWithDefaults

`func NewRegisterLocalUser429ResponseWithDefaults() *RegisterLocalUser429Response`

NewRegisterLocalUser429ResponseWithDefaults instantiates a new RegisterLocalUser429Response object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetError

`func (o *RegisterLocalUser429Response) GetError() string`

GetError returns the Error field if non-nil, zero value otherwise.

### GetErrorOk

`func (o *RegisterLocalUser429Response) GetErrorOk() (*string, bool)`

GetErrorOk returns a tuple with the Error field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetError

`func (o *RegisterLocalUser429Response) SetError(v string)`

SetError sets Error field to given value.

### HasError

`func (o *RegisterLocalUser429Response) HasError() bool`

HasError returns a boolean if a field has been set.

### GetCode

`func (o *RegisterLocalUser429Response) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *RegisterLocalUser429Response) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *RegisterLocalUser429Response) SetCode(v string)`

SetCode sets Code field to given value.

### HasCode

`func (o *RegisterLocalUser429Response) HasCode() bool`

HasCode returns a boolean if a field has been set.

### GetDetails

`func (o *RegisterLocalUser429Response) GetDetails() ErrorDetails`

GetDetails returns the Details field if non-nil, zero value otherwise.

### GetDetailsOk

`func (o *RegisterLocalUser429Response) GetDetailsOk() (*ErrorDetails, bool)`

GetDetailsOk returns a tuple with the Details field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetDetails

`func (o *RegisterLocalUser429Response) SetDetails(v ErrorDetails)`

SetDetails sets Details field to given value.

### HasDetails

`func (o *RegisterLocalUser429Response) HasDetails() bool`

HasDetails returns a boolean if a field has been set.

### GetTimestamp

`func (o *RegisterLocalUser429Response) GetTimestamp() time.Time`

GetTimestamp returns the Timestamp field if non-nil, zero value otherwise.

### GetTimestampOk

`func (o *RegisterLocalUser429Response) GetTimestampOk() (*time.Time, bool)`

GetTimestampOk returns a tuple with the Timestamp field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetTimestamp

`func (o *RegisterLocalUser429Response) SetTimestamp(v time.Time)`

SetTimestamp sets Timestamp field to given value.

### HasTimestamp

`func (o *RegisterLocalUser429Response) HasTimestamp() bool`

HasTimestamp returns a boolean if a field has been set.

### GetPath

`func (o *RegisterLocalUser429Response) GetPath() string`

GetPath returns the Path field if non-nil, zero value otherwise.

### GetPathOk

`func (o *RegisterLocalUser429Response) GetPathOk() (*string, bool)`

GetPathOk returns a tuple with the Path field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetPath

`func (o *RegisterLocalUser429Response) SetPath(v string)`

SetPath sets Path field to given value.

### HasPath

`func (o *RegisterLocalUser429Response) HasPath() bool`

HasPath returns a boolean if a field has been set.

### GetRequestId

`func (o *RegisterLocalUser429Response) GetRequestId() string`

GetRequestId returns the RequestId field if non-nil, zero value otherwise.

### GetRequestIdOk

`func (o *RegisterLocalUser429Response) GetRequestIdOk() (*string, bool)`

GetRequestIdOk returns a tuple with the RequestId field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRequestId

`func (o *RegisterLocalUser429Response) SetRequestId(v string)`

SetRequestId sets RequestId field to given value.

### HasRequestId

`func (o *RegisterLocalUser429Response) HasRequestId() bool`

HasRequestId returns a boolean if a field has been set.

### GetRetryAfter

`func (o *RegisterLocalUser429Response) GetRetryAfter() int32`

GetRetryAfter returns the RetryAfter field if non-nil, zero value otherwise.

### GetRetryAfterOk

`func (o *RegisterLocalUser429Response) GetRetryAfterOk() (*int32, bool)`

GetRetryAfterOk returns a tuple with the RetryAfter field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetRetryAfter

`func (o *RegisterLocalUser429Response) SetRetryAfter(v int32)`

SetRetryAfter sets RetryAfter field to given value.

### HasRetryAfter

`func (o *RegisterLocalUser429Response) HasRetryAfter() bool`

HasRetryAfter returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


