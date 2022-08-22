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

        # We have to know what markets and algos are on Binance so that we can pull orders using the market
        self.__markets: List[str] = []
        self.__algos: List[str] = []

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

    # Is this binance-only or generic? I don't think coinbase has it
    @property
    def username(self) -> str:
        return self.username

    def load(self) -> List[AbstractTransaction]:
        result: List[AbstractTransaction] = []
        in_transactions: List[InTransaction] = []
        out_transactions: List[OutTransaction] = []
        intra_transactions: List[IntraTransaction] = []

        ccxt_markets: Any = self.client.fetch_markets()
        for market in ccxt_markets:
            self.__logger.debug("Market: %s", json.dumps(market))
            self.markets.append(market[_ID])

        # The algo snippet uses sapiGetMiningPubAlgoList() and seems binance-only, so it would go in the binance subclass
        # if self.username:
        #    binance_algos = self.client.sapiGetMiningPubAlgoList()
        #...

        self._process_deposits(in_transactions, out_transactions, intra_transactions)
        self._process_withdrawals(out_transactions, intra_transactions)

        self._process_trades(in_transactions, out_transactions)

        self._process_gains(in_transactions, out_transactions)

        result.extend(in_transactions)
        result.extend(out_transactions)
        result.extend(intra_transactions)

        return result

    def _process_deposits(
        self,
        in_transactions: List[InTransaction],
        out_transactions: List[OutTransaction],
        intra_transactions: List[IntraTransaction],
    ) -> None:

        current_start = self.start_time_ms
        now_time = int(datetime.now().timestamp()) * _MS_IN_SECOND

        # This fiat payment snippet uses sapiGetFiatPayments() and seems binance-only, so it would go in the binance subclass
#        fiat_payments = self.client.sapiGetFiatPayments(params=({_TRANSACTION_TYPE: 0, _BEGIN_TIME: self.start_time_ms, _END_TIME: now_time}))

        # Example of how pagination details would work
        while current_start < now_time:
            # The CCXT function only retrieves fiat deposits if you provide a valid 'legalMoney' code as variable.
            crypto_deposits = self.client.fetch_deposits(params=self.__method_2_pagination_details(self.client.fetch_deposits).parameters)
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