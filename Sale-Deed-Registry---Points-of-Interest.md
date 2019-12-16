Here you see some of the most interesting Smart Contract aspects.

Below is the code snippet of try getting the receipt information. It's making use of a pooling approach to constantly try to get the receipt information with a specific timeout.

```
        /// <summary>
        /// Try getting the receipt response until the specified timeout
        /// </summary>
        /// <param name="saleRegistryFacade"></param>
        /// <param name="transactionId"></param>
        /// <param name="waitTimeInMinutes"></param>
        /// <returns>ReceiptResponse</returns>
        public async Task<ReceiptResponse> TryReceiptResponse(string transactionId,
            int waitTimeInMinutes = 10, int sleepTime = 1000)
        {
            DateTime dateTime = DateTime.Now;
            DateTime dateTimeMax = dateTime.AddMinutes(waitTimeInMinutes);
            ReceiptResponse receiptInfo = null;

            // Wait until you get a Receipt Info
            while (dateTime < dateTimeMax)
            {
                receiptInfo = await GetReceiptInfo(transactionId);
                if (receiptInfo != null)
                {
                    if(receiptInfo.success)
                        break;
                    if (receiptInfo.error != null)
                        throw new ApplicationException(receiptInfo.error.ToString());
                }
                Thread.Sleep(sleepTime);
            }

            return receiptInfo;
        }

        /// <summary>
        /// Get the V1 Receipt Response
        /// </summary>
        /// <param name="txId">Transaction Id</param>
        /// <returns>HttpResponseMessage</returns>
        public async Task<ReceiptResponse> GetReceiptInfo(string txId)
        {
            using (var httpClient = new HttpClient())
            {
                using (var request = new HttpRequestMessage(new HttpMethod("GET"), 
                    $"{baseUrl}/api/SmartContracts/receipt?txHash={txId}"))
                {
                    request.Headers.TryAddWithoutValidation("accept", "application/json");
                    var response = await httpClient.SendAsync(request);

                    if (response.IsSuccessStatusCode)
                    {
                        string responseJson = await response.Content.ReadAsStringAsync();
                        var receiptResponse = JsonConvert.DeserializeObject<ReceiptResponse>(responseJson);
                        return receiptResponse;
                    }
                }
                return null;
            }
        }
```

Below is the code snippet on how we get the SaleDeedRegistry Smart Contract Application State based on the specified Asset Id.

```
        /// <summary>
        /// Get the Property State
        /// </summary>
        /// <param name="requestEntity">RequestEntity</param>
        /// <returns>HttpResponseMessage</returns>
        public async Task<HttpResponseMessage> GetPropertyState(SaleDeedRegistryRequest requestEntity)
        {
            using (var httpClient = new HttpClient())
            {
                using (var httpRequest = new HttpRequestMessage(new HttpMethod("POST"), 
                   $"{baseUrl}/api/contract/{contractAddress}/method/GetPropertyState"))
                {
                    SetRequestHeader(requestEntity, httpRequest);

                    httpRequest.Content = new StringContent("{  \"assetId\": \"{0}\"}".Replace("{0}", requestEntity.AssetId));
                    httpRequest.Content.Headers.ContentType = new MediaTypeHeaderValue("application/json");

                    var response = await httpClient.SendAsync(httpRequest);                   
                    return response;
                }
            }
        }
```