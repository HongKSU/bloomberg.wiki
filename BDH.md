=@BDH("SPCBDM Index","px_last","02/28/2017","")
=@BDH("SPCBLC Index","px_last","02/28/2017","")
=@BDH("SPCBXM Index","px_last","02/28/2017","")
=@BDH("SPCBXL Index","px_last","02/28/2017","")
=BDP("SPBTC Index","HISTORY_START_DT")
=BDP("SPCLXM Index","HISTORY_START_DT")
=BDP("SPCC5 Index","HISTORY_START_DT")
=BDP("SPCC10 Index","HISTORY_START_DT")
=BDP("SPCC10S Index","HISTORY_START_DT")

 BDP is for current data and BDH pulls historical data

 =BDP("SPETHCC Index","HISTORY_START_DT")
 =BDP("LXFW50 Index","px_last","2023") this would be the formula

    Index, priceType, start data, ending date, fx=gbp is the currency

=BDH("LXFW50 Index", "PX_LAST", "01/01/23", "01/31/23","fx=gbp")

=BDP("LXFW50 Index","px_last","2023") this would be the formula

=BDH("LXFW50 Index", "PX_LAST", "01/01/23", "01/31/23","fx=gbp") 




 


=BDH("SPCLXM Index","px_last","03/19/2018", "")
=BDH("SPCC5 Index","px_last","03/16/2018", "")
=BDH("SPCC10 Index","px_last","03/16/2018", "")
=BDH("SPCC10S Index","px_last","03/16/2018", "")



=BDP("SPBTC Index","PX_LAST", "TIME_ZONE_OVERRIDE=EST") but it doesn't seem to do anything because =@BDH("SPBTC Index","PX_LAST", "20221010","","TIME_ZONE_OVERRIDE=CET","cols=2;rows=6") pulls the same thing



