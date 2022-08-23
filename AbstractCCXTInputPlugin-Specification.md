The objective of this abstract superclass is to reduce as much as possible the effort to bring up a new data loader plugin in DaLI.

```
class _AbstractPaginationDetails:
    ...

class DateBasedPaginationDetails(_AbstractPaginationDetails):
    ...

class IdBasedPaginationDetails(_AbstractPaginationDetails):
    ...

class PageNumberBasedPaginationDetails(_AbstractPaginationDetails):
    ...

# Don't know if the default table makes sense...
_DEFAULT_METHOD_2_PAGINATION_DETAILS: Dict[..., _AbstractPaginationDetails] = {
    ...
}

# The method_2_pagination_details maps client methods to pagination details, so that it's possible to have one pagination detail per method. This mapping is passed in from the subclass at instantiation time.
class AbstractCCXTInputPlugin(AbstractInputPlugin):

    def __init__(
        self,
        account_holder: str,
        api_key: str,
        api_secret: str,
        native_fiat: str,
        username: Optional[str] = None,
        method_2_pagination_details: Dict[..., _AbstractPaginationDetails] = _DEFAULT_METHOD_2_PAGINATION_DETAILS,
    ) -> None:

        super().__init__(account_holder, native_fiat)
        self.__api_key = api_key
        self.__api_secret = api_secret
        self.__logger: logging.Logger = self.logger()
        self.__cache_key: str = self.cache_key()
        self.__client: Exchange = self.initialize_client()
        self.__username: Optional[str] = username
        self.__method_2_pagination_details: Dict[..., _AbstractPaginationDetails] = method_2_pagination_details

        # We have to know what markets exist so that we can pull orders using the market
        self.__markets: List[str] = []

        # We will have a default start time of July 13th, 2017 since Binance Exchange officially launched on July 14th Beijing Time.
        self.__start_time: datetime = datetime(2017, 7, 13, 0, 0, 0, 0)
        self.__start_time_ms: int = int(self.start_time.timestamp()) * _MS_IN_SECOND

    def name(self) -> Optional[str]:
        raise NotImplementedError("Abstract method")

    def cache_key(self) -> Optional[str]:
        raise NotImplementedError("Abstract method")

    def logger(self) -> logging.Logger:
        raise NotImplementedError("Abstract method")

    def initialize_client(self) -> Exchange:
        raise NotImplementedError("Abstract method")

    @property
    def api_key(self) -> str:
        return self.api_key

    @property
    def api_secret(self) -> str:
        return self.api_secret

    def load(self) -> List[AbstractTransaction]:
        result: List[AbstractTransaction] = []
        in_transactions: List[InTransaction] = []
        out_transactions: List[OutTransaction] = []
        intra_transactions: List[IntraTransaction] = []
        processed_account_results: List[_ProcessAccountResult] = []

        ccxt_markets: Any = self.client.fetch_markets()
        for market in ccxt_markets:
            self.__logger.debug("Market: %s", json.dumps(market))
            self.markets.append(market[_ID])

        # TODO - pull valid fiat from abstract_converter_plugin? 
        # This is sometimes needed to filter out buys from conversions.

        # For Binance.com the unified function for fetch_deposits() only retrieves crypto deposits unless given a fiat iso code.
        # We will have to use the implicit API 
        processed_account_results.extend(self._process_deposits(in_transactions, out_transactions, intra_transactions))

        self._process_withdrawals(out_transactions, intra_transactions)

        self._process_trades(in_transactions, out_transactions)

        self._process_gains(in_transactions, out_transactions)

        self._process_implicit_api(in_transactions, out_transactions, intra_transactions)

        for processed_result in processed_account_results:
             result.extend(processed_result.in_transactions)
             result.extend(processed_result.out_transactions)
             result.extend(processed_result.intra_transactions)

        return result

    def _process_deposits(
        self,
        in_transactions: List[InTransaction],
        out_transactions: List[OutTransaction],
        intra_transactions: List[IntraTransaction],
    ) -> None:

        current_start = self.start_time_ms
        # This can actually be replaced with the exchange's current time - exchange.milliseconds ()
        # now_time = int(datetime.now().timestamp()) * _MS_IN_SECOND

        pagination_details: AbstractPaginationDetails = self.__method_2_pagination_details(self.client.fetch_deposits)
        date_based_pagination: bool = isinstance(pagination_details, DateBasedPaginationDetails)

        # Example of how pagination details would work
        while len(crypto_deposits) or (date_based_pagination and current_start < self.__client.milliseconds ()):
            crypto_deposits = self.__client.fetch_deposits(params=pagination_details.parameters)
        ...

    def _process_gains(self, in_transactions: List[InTransaction], out_transactions: List[OutTransaction]) -> None:
        ...

    def _process_trades(self, in_transactions: List[InTransaction], out_transactions: List[OutTransaction]) -> None:
        ...

    def _process_withdrawals(self, out_transactions: List[OutTransaction], intra_transactions: List[IntraTransaction]) -> None:
        ...

    def _process_buy(
        self, transaction: Any, in_transaction_list: List[InTransaction], out_transaction_list: List[OutTransaction], notes: Optional[str] = None
    ) -> None:
        ...

    def _process_deposit(self, transaction: Any, in_transaction_list: List[InTransaction], notes: Optional[str] = None) -> None:
        ...

    def _process_gain(self, transaction: Any, transaction_type: Keyword, in_transaction_list: List[InTransaction], notes: Optional[str] = None) -> None:
        ...

    def _process_sell(self, transaction: Any, out_transaction_list: List[OutTransaction], notes: Optional[str] = None) -> None:
        ...

    def _process_transfer(self, transaction: Any, intra_transaction_list: List[IntraTransaction]) -> None:
        ...

    def _process_withdrawal(self, transaction: Any, out_transaction_list: List[OutTransaction], notes: Optional[str] = None) -> None:
        ...
```