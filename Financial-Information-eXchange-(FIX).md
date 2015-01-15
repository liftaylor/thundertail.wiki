## Fix Versions
    FIX.2.7-4.0
    FIX.4.1
    FIX.4.2
    FIX.4.3
    FIX.4.4
    FIX.5.0-5.0SP1
    FIX.5.0SP2+ 
1. All the examples in this page are based on **FIX.4.2**
2. **FIXML** is not discussed here.



##  New Order Single -- Simple Structure
### Brief
BUY 100 CVS MKT DAY
### Raw Message
8=FIX.4.2^A 9=145^A 35=D^A 34=4^A 49=ABC_DEFG01^A 52=20090323-15:40:29^A 56=CCG^A
115=XYZ^A 11=NF 0542/03232009^A 54=1^A 38=100^A 55=CVS^A 40=1^A 59=0^A 47=A^A
60=20090323-15:40:29^A 21=1^A 207=N^A 10=139^A
### Details
| Tag| Value| Tag Name|
| :-------------:|:-------------:| :-------------:|
|8|FIX.4.2|BeginString|
|9|145|BodyLength|
|10|139|CheckSum|
|11|NF 0542/03232009|ClOrdID|
|21|1|HandlInst|
|34|4|MsgSeqNum|
|35|D|MsgType|
|38|100|OrderQty|
|40|1|OrdType|
|47|A|Rule80A|
|49|ABC_DEFG01|SenderCompID|
|52|20090323-15:40:29|SendingTime|
|54|1|Side|
|55|CVS|Symbol|
|56|CCG|TargetCompID|
|59|0|TimeInForce|
|60|20090323-15:40:29|TransactTime|
|115|XYZ|OnBehalfOfCompID|
|207|N|SecurityExchange |
Ref:[http://www1.nyse.com/pdfs/NYSE_CCG_FIX_Sample_Messagesv4.2.pdf](http://www1.nyse.com/pdfs/NYSE_CCG_FIX_Sample_Messagesv4.2.pdf)

###Another Raw Message Example
8=FIX.4.2<SOH>9=153<SOH>35=D<SOH>49=BLP<SOH>56=SCHB<SOH>34=1<SOH>50=30737<SOH>97=Y<SOH>
52=20000809-20:20:50<SOH>11=90001008<SOH>1=10030003<SOH>21=2<SOH>55=TESTA<SOH>54=1<SOH>38=4000<SOH>
40=2<SOH>59=0<SOH>44=30<SOH>47=I<SOH>60=20000809-18:20:32<SOH>10=061<SOH>

Ref: [http://corp-web.b2bits.com/fixanet/doc/html/html/464a7a55-67c0-483d-95e4-18aa083715b1.htm](http://corp-web.b2bits.com/fixanet/doc/html/html/464a7a55-67c0-483d-95e4-18aa083715b1.htm)

##  New Order Single -- Full Structure

| Tag| Field Name| Req'd|Comments|
| :-------------:|:-------------:| :-------------:| :-------------:|
| [MessageHeader ](http://www.onixs.biz/fix-dictionary/4.2/compBlock_StandardHeader.html)| MessageHeader  |	 Y 	|MsgType <35> = D|
|11 |	ClOrdID |	Y 	|Unique identifier of the order as assigned by institution.|
|109 |	ClientID |	N |	Used for firm identification in third-party transactions (should not be a substitute for OnBehalfOfCompID <115>/DeliverToCompID <128>).|
|76 	|ExecBroker 	|N |	Used for firm identification in third-party transactions (should not be a substitute for OnBehalfOfCompID <115>/DeliverToCompID <128>).|
|1 |	Account |	N 	||
|78 |	NoAllocs| 	N 	|Number of repeating groups for pre-trade allocation|
|=> 	79 |	AllocAccount |	N| 	Required if NoAllocs <78> > 0. Must be first field in repeating group.|
|=> 80 |AllocShares |	N  | |	
|63 |	SettlmntTyp |	N |	Absence of this field is interpreted as Regular.|
|64 |	FutSettDate |	N 	|Required when SettlmntTyp <63> = 6 (Future) or SettlmntTyp <63> = 8 (Sellers Option)|
|21 |	HandlInst |	Y 	||
|18 |	ExecInst |	N |Can contain multiple instructions, space delimited. If OrdType <40>=P, exactly one of the following values (ExecInst <18> = L, R, M, P, O, T, or W) must be specified.|
|110 	|MinQty |	N 	||
|111 |	MaxFloor |	N 	||
|100 |	ExDestination |	N 	||
|386 |	NoTradingSessions |	N 	|Specifies the number of repeating TradingSessionIDs|
|=> 	336 	|TradingSessionID |	N 	|Required if NoTradingSessions <386> is > 0.|
|81 |	ProcessCode |	N |	Used to identify soft trades at order entry.|
|55 |	Symbol| 	Y 	||
|65 |	SymbolSfx| 	N ||	
|48 |	SecurityID| 	N ||	
|22  |IDSource |	N ||	
|167 |	SecurityType 	|N |	Must be specified if a Future or Option. If a Future: Symbol <55>, SecurityType <167>, and MaturityMonthYear <200> are required. If an Option: Symbol <55>, SecurityType <167>, MaturityMonthYear <200>, PutOrCall <201>, and StrikePrice <202> are required.
|200 |	MaturityMonthYear |	N |	Specifiesthe month and year of maturity. Required if MaturityDay <205> is specified.|
|205 |	MaturityDay |	N |	Can be used in conjunction with MaturityMonthYear <200> to specify a particular maturity date.|
|201 |	PutOrCall| 	N |	For Options.|
|202 |	StrikePrice |	N |	For Options.|
|206| 	OptAttribute| 	N |	For Options.|
|231| 	ContractMultiplier |	N |	For Fixed Income, Convertible Bonds, Derivatives, etc. Note: If used, quantities should be expressed in the "nominal" (e.g. contracts vs. shares) amount.|
|223| 	CouponRate| 	N |	For Fixed Income.|
|207| 	SecurityExchange |	N |	Can be used to identify the security.|
|106 |	Issuer| 	N ||	
|348 |	EncodedIssuerLen |	N 	|Must be set if EncodedIssuer <349> field is specified and must immediately precede it.|
|349 |	EncodedIssuer |	N 	|Encoded (non-ASCII characters) representation of the Issuer <106> field in the encoded format specified via the MessageEncoding <347> field.|
|107| 	SecurityDesc |	N ||	
|350 |	EncodedSecurityDescLen| 	N 	|Must be set if EncodedSecurityDesc <351> field is specified and must immediately precede it.|
|351 |	EncodedSecurityDesc |	N |	Encoded (non-ASCII characters) representation of the SecurityDesc <107> field in the encoded format specified via the MessageEncoding <347> field.|
|140 |	PrevClosePx| 	N |	Useful for verifying security identification|
|54 |	Side| 	Y ||	
|114 |	LocateReqd |	N |	Required for short sell orders|
|60| 	TransactTime |	Y |	Time this order request was initiated/released by the trader or trading system.|
|38 |	OrderQty |	N |	Either CashOrderQty <152> or OrderQty <38> is required. Note that either, but not both, CashOrderQty <152> or OrderQty <38> should be specified.|
|152 |	CashOrderQty| 	N |	Either CashOrderQty <152> or OrderQty <38> is required. Note that either, but not both, CashOrderQty <152> or OrderQty <38> should be specified. Specifies the approximate 'monetary quantity' for the order. Broker is responsible for converting and calculating OrderQty <38> in shares for subsequent messages.|
|40 |	OrdType |	Y ||	
|44 |	Price |	N |	Required for limit OrdTypes. For F/X orders, should be the 'all-in' rate (spot rate adjusted for forward points). Can be used to specify a limit price for a pegged order, previously indicated, etc.|
|99| 	StopPx |	N |	Required for OrdType <40> = 'Stop' or OrdType <40> = 'Stop limit'.|
|15 |	Currency |	N ||	
|376| 	ComplianceID |	N 	||
|377| 	SolicitedFlag| 	N ||	
|23 |	IOIid 	|N |	Required for Previously Indicated Orders (OrdType <40>=E)|
|117 |	QuoteID |	N |	Required for Previously Quoted Orders (OrdType <40>=D)|
|59 |	TimeInForce |	N |	Absence of this field indicates Day order|
|168 |	EffectiveTime |	N |	Can specify the time at which the order should be considered valid|
|432 |	ExpireDate |	N |	Conditionally required if TimeInForce <59> = GTD and ExpireTime <126> is not specified.|
|126 |	ExpireTime| 	N |	Conditionally required if TimeInForce <59> = GTD and ExpireDate <432> is not specified.|
|427| 	GTBookingInst| 	N |	States whether executions are booked out or accumulated on a partially filled GT order|
|12 |	Commission |	N ||	
|13 |	CommType |	N 	||
|47 |	Rule80A(aka OrderCapacity) |	N ||	
|121| 	ForexReq |	N 	|Indicates that broker is requested to execute a Forex accommodation trade in conjunction with the security trade.|
|120 |	SettlCurrency| 	N |	Required if ForexReq <121> = Y.|
|58 |	Text |	N ||	
|354 |	EncodedTextLen| 	N 	|Must be set if EncodedText <355> field is specified and must immediately precede it.|
|355 |	EncodedText |	N |Encoded (non-ASCII characters) representation of the Text <58> field in the encoded format specified via the MessageEncoding <347> field.|
|193 |	FutSettDate2| 	N 	|Can be used with OrdType <40> = 'Forex - Swap' to specify the 'value date' for the future portion of a F/X swap.|
|192 |	OrderQty2 |	N |	Can be used with OrdType <40> = 'Forex - Swap' to specify the order quantity for the future portion of a F/X swap.|
|77 |	OpenClose 	|N 	|For options|
|203 	|CoveredOrUncovered |	N 	|For options|
|204 |	CustomerOrFirm| 	N 	|For options when delivering the order to execution system/exchange.|
|210 |	MaxShow |	N 	||
|211 |	PegDifference |	N |	Amount (signed) added to the price of the peg
|388 |	DiscretionInst |	N 	|Code to identify the price a DiscretionOffset <389> is related to and should be mathematically added to. Required if DiscretionOffset <389> is specified.|
|389 |	DiscretionOffset |	N 	|Amount (signed) added to the 'related to' price specified via DiscretionInst <388>.|
|439 |	ClearingFirm |	N 	||
|440 |	ClearingAccount |	N 	||
|[MessageTrailer](http://www.onixs.biz/fix-dictionary/4.2/compBlock_StandardTrailer.html) | MessageTrailer|	 Y 	|
Ref: [http://www.onixs.biz/fix-dictionary/4.2/msgType_D_68.html](http://www.onixs.biz/fix-dictionary/4.2/msgType_D_68.html)