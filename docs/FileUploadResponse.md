# FileUploadResponse

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Success** | Pointer to **bool** | Whether the upload succeeded. | [optional] 
**Message** | Pointer to **string** |  | [optional] 
**File** | Pointer to [**FileMetadata**](FileMetadata.md) |  | [optional] 
**Files** | Pointer to [**[]FileMetadata**](FileMetadata.md) | Uploaded file metadata array. The server returns an array even for a single-file upload. Populate from the server files field; fall back to [file] when files is absent. | [optional] 

## Methods

### NewFileUploadResponse

`func NewFileUploadResponse() *FileUploadResponse`

NewFileUploadResponse instantiates a new FileUploadResponse object
This constructor will assign default values to properties that have it defined,
and makes sure properties required by API are set, but the set of arguments
will change when the set of required properties is changed

### NewFileUploadResponseWithDefaults

`func NewFileUploadResponseWithDefaults() *FileUploadResponse`

NewFileUploadResponseWithDefaults instantiates a new FileUploadResponse object
This constructor will only assign default values to properties that have it defined,
but it doesn't guarantee that properties required by API are set

### GetSuccess

`func (o *FileUploadResponse) GetSuccess() bool`

GetSuccess returns the Success field if non-nil, zero value otherwise.

### GetSuccessOk

`func (o *FileUploadResponse) GetSuccessOk() (*bool, bool)`

GetSuccessOk returns a tuple with the Success field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetSuccess

`func (o *FileUploadResponse) SetSuccess(v bool)`

SetSuccess sets Success field to given value.

### HasSuccess

`func (o *FileUploadResponse) HasSuccess() bool`

HasSuccess returns a boolean if a field has been set.

### GetMessage

`func (o *FileUploadResponse) GetMessage() string`

GetMessage returns the Message field if non-nil, zero value otherwise.

### GetMessageOk

`func (o *FileUploadResponse) GetMessageOk() (*string, bool)`

GetMessageOk returns a tuple with the Message field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetMessage

`func (o *FileUploadResponse) SetMessage(v string)`

SetMessage sets Message field to given value.

### HasMessage

`func (o *FileUploadResponse) HasMessage() bool`

HasMessage returns a boolean if a field has been set.

### GetFile

`func (o *FileUploadResponse) GetFile() FileMetadata`

GetFile returns the File field if non-nil, zero value otherwise.

### GetFileOk

`func (o *FileUploadResponse) GetFileOk() (*FileMetadata, bool)`

GetFileOk returns a tuple with the File field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFile

`func (o *FileUploadResponse) SetFile(v FileMetadata)`

SetFile sets File field to given value.

### HasFile

`func (o *FileUploadResponse) HasFile() bool`

HasFile returns a boolean if a field has been set.

### GetFiles

`func (o *FileUploadResponse) GetFiles() []FileMetadata`

GetFiles returns the Files field if non-nil, zero value otherwise.

### GetFilesOk

`func (o *FileUploadResponse) GetFilesOk() (*[]FileMetadata, bool)`

GetFilesOk returns a tuple with the Files field if it's non-nil, zero value otherwise
and a boolean to check if the value has been set.

### SetFiles

`func (o *FileUploadResponse) SetFiles(v []FileMetadata)`

SetFiles sets Files field to given value.

### HasFiles

`func (o *FileUploadResponse) HasFiles() bool`

HasFiles returns a boolean if a field has been set.


[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


