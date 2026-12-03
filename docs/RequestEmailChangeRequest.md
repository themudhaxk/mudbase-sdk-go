# RequestEmailChangeRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**CurrentPassword** | **string** | The user&#39;s current password. | 
**NewEmail** | **string** | The new email address to change to. | 

## Methods

### NewRequestEmailChangeRequest

`func NewRequestEmailChangeRequest(currentPassword string, newEmail string, ) *RequestEmailChangeRequest`

NewRequestEmailChangeRequest instantiates a new RequestEmailChangeRequest object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewRequestEmailChangeRequestWithDefaults

`func NewRequestEmailChangeRequestWithDefaults() *RequestEmailChangeRequest`

NewRequestEmailChangeRequestWithDefaults instantiates a new RequestEmailChangeRequest object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetCurrentPassword

`func (o *RequestEmailChangeRequest) GetCurrentPassword() string`

GetCurrentPassword returns the CurrentPassword field if non-nil, zero value otherwise.

### GetCurrentPasswordOk

`func (o *RequestEmailChangeRequest) GetCurrentPasswordOk() (*string, bool)`

GetCurrentPasswordOk returns a tuple with the CurrentPassword field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetCurrentPassword

`func (o *RequestEmailChangeRequest) SetCurrentPassword(v string)`

SetCurrentPassword sets CurrentPassword field to given value.


### GetNewEmail

`func (o *RequestEmailChangeRequest) GetNewEmail() string`

GetNewEmail returns the NewEmail field if non-nil, zero value otherwise.

### GetNewEmailOk

`func (o *RequestEmailChangeRequest) GetNewEmailOk() (*string, bool)`

GetNewEmailOk returns a tuple with the NewEmail field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetNewEmail

`func (o *RequestEmailChangeRequest) SetNewEmail(v string)`

SetNewEmail sets NewEmail field to given value.



[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


