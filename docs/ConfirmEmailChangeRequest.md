# ConfirmEmailChangeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Code** | **string** | The 6-digit numeric confirmation code sent to the new address. | 

## Methods

### NewConfirmEmailChangeRequest

`func NewConfirmEmailChangeRequest(code string, ) *ConfirmEmailChangeRequest`

NewConfirmEmailChangeRequest instantiates a new ConfirmEmailChangeRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewConfirmEmailChangeRequestWithDefaults

`func NewConfirmEmailChangeRequestWithDefaults() *ConfirmEmailChangeRequest`

NewConfirmEmailChangeRequestWithDefaults instantiates a new ConfirmEmailChangeRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCode

`func (o *ConfirmEmailChangeRequest) GetCode() string`

GetCode returns the Code field if non-nil, zero value otherwise.

### GetCodeOk

`func (o *ConfirmEmailChangeRequest) GetCodeOk() (*string, bool)`

GetCodeOk returns a tuple with the Code field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCode

`func (o *ConfirmEmailChangeRequest) SetCode(v string)`

SetCode sets Code field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


