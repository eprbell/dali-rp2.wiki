The objective of this abstract superclass is to reduce as much as possible the effort to bring up a new data loader plugin in DaLI.

```
class AbstractPaginationDetails:
    ...

class DateBasedPaginationDetails(AbstractPaginationDetails):
    ...

class IdBasedPaginationDetails(AbstractPaginationDetails):
    ...

class PageNumberBasedPaginationDetails(AbstractPaginationDetails):
    ...

# Don't know if the default table makes sense...
# eprbell: let's get rid of this and use abstract methods instead (get_process_deposits_pagination_details(), etc.)
#_DEFAULT_METHOD_2_PAGINATION_DETAILS: Dict[..., AbstractPaginationDetails] = {
#    ...
#}

# eprbell: I'd rather have these as abstract methods and force the subclass to redefine them
# Default names
_DEFAULT_PLUGIN_NAME: str = "Abstract_CCXT_Plugin"
_DEFAULT_EXCHANGE_NAME: str = "CCXT_Compatible_Exchange"

# The method_2_pagination_details maps client methods to pagination details, so that it's possible to have one pagination detail per method. This mapping is passed in from the subclass at instantiation time.
class AbstractCCXTInputPlugin(AbstractInputPlugin):

    def __init__(
        self,
        account_holder: str,
        native_fiat: str,
#        method_2_pagination_details: Dict[..., _AbstractPaginationDetails] = _DEFAULT_METHOD_2_PAGINATION_DETAILS,
        exchange_start_time: Optional[datetime],
    ) -> None:

        super().__init__(account_holder, native_fiat)
        self.__logger: logging.Logger = self.logger()
        self.__cache_key: str = self.cache_key()
        self.__client: Exchange = self.initialize_client()
        # username is specific to Binance, only needed for mining

        # eprbell: let's get rid of this and use abstract methods instead (get_process_deposits_pagination_details(), etc.)
#        self.__method_2_pagination_details: Dict[..., _AbstractPaginationDetails] = method_2_pagination_details

        # We have to know what markets exist so that we can pull orders using the market
        self.__markets: List[str] = []

        self.__start_time: datetime = exchange_start_time
        self.__start_time_ms: int = int(self.start_time.timestamp()) * _MS_IN_SECOND

    def name(self) -> Optional[str]:
        raise NotImplementedError("Abstract method")

    def cache_key(self) -> Optional[str]:
        raise NotImplementedError("Abstract method")

    def logger(self) -> logging.Logger:
        raise NotImplementedError("Abstract method")

    def initialize_client(self) -> Exchange:
        raise NotImplementedError("Abstract method")

    # eprbell: yes, have these as abstract methods (raising NotImplementedError) and force the subclass to redefine them. Plugin name is already defined above as name()
    # Force these to be overridden?
#    def plugin_name(self) -> str:
#        return _DEFAULT_PLUGIN_NAME

    # eprbell: also, abstract method raising NotImplementedError
    # eprbell: what is the difference between exchange_name and plugin_name?    
    def exchange_name(self) -> str:
#        return _DEFAULT_EXCHANGE_NAME
        raise NotImplementedError("Abstract method")

    def get_process_deposits_pagination_details(self) -> AbstractPaginationDetails:
        raise NotImplementedError("Abstract method")

    def get_process_withdrawals_pagination_details(self) -> AbstractPaginationDetails:
        raise NotImplementedError("Abstract method")

    def get_process_trades_pagination_details(self) -> AbstractPaginationDetails:
        raise NotImplementedError("Abstract method")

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
        # eprbell: sounds good: superclass uses unified, subclasses can add implicit
        processed_account_results.extend(self._process_deposits(in_transactions, out_transactions, intra_transactions))

        processed_account_results.extend(self._process_withdrawals(out_transactions, intra_transactions))

        processed_account_results.extend(self._process_trades(in_transactions, out_transactions))

        # No unified functions for gains, they will have to be resolved with the implicit API
        # eprbell: ok
        processed_account_results.extend(self._process_implicit_api(in_transactions, out_transactions, intra_transactions)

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
        # eprbell: ok
        # now_time = int(datetime.now().timestamp()) * _MS_IN_SECOND

        # eprbell: let's get rid of this and use abstract methods instead (get_process_deposits_pagination_details(), etc.)
#        pagination_details: AbstractPaginationDetails = self.__method_2_pagination_details(self.client.fetch_deposits)
         # eprbell: The runtime check is probably no longer necessary, since 
#        date_based_pagination: bool = isinstance(pagination_details, DateBasedPaginationDetails)
        pagination_details: AbstractPaginationDetails = self.get_process_deposit_pagination_details()

        # Example of how pagination details would work
#        while len(crypto_deposits) or (date_based_pagination and current_start < self.__client.milliseconds ()):
        # eprbell: could we do something like this?
        while pagination_details.evaluate_loop_expression(...)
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