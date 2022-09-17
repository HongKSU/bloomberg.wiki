:15:52 VICTOR LI : Can I find Goldman Sachs Non-Profitable Technology Index in Bloomberg
20:15:56 BLOOMBERG HELP DESK : A specialist will assist you shortly.
20:16:23 BLOOMBERG HELP DESK : Hello, you have reached Matthew Lui from the Bloomberg Help Desk. I would be assisting you today, Victor
20:16:41 VICTOR LI : Can I find Goldman Sachs Non-Profitable Technology Index in Bloomberg
20:17:16 BLOOMBERG HELP DESK : Typing 'non profitable tech' in the command line returns GSXUNPTC Index <GO> as a suggested security - is this what you are looking for?
20:18:45 VICTOR LI : I thought the ticker is "GSCBNPTC:
20:19:31 VICTOR LI : So GSXUNPTC is the index I am looking, right?
20:19:35 BLOOMBERG HELP DESK : I am afraid I do not locate a ticker with that acronym on the Terminal
20:19:49 VICTOR LI : You are right. I did not find it either
20:20:06 BLOOMBERG HELP DESK : Looking at the DES <GO> page of the index I provided earlier, it shows it is consists of non-profitable US listed companies in innovative industries
20:20:11 VICTOR LI : I just want to confirm the ticker is "Goldman Sachs Non-Profitable Technology Index "
20:21:57 BLOOMBERG HELP DESK : Yes it says GS Non Profitable Tech in the DES <GO> page of the index as well
20:22:15 VICTOR LI : How could I download the historical data? It says the index
20:23:33 BLOOMBERG HELP DESK : If you want historical values, you can create a BDH formula using this format =BDH( Security, Field, Start Date, End Date, [optional parameter(s)]).

=bdh("GSXUNPTC Index","px_last","20200101","")

For your reference, if you are interested in learning more about formula construction, you may also have a look at HELP DAPI <GO> > Constructing Formulas tab on the left panel. Data fields can be searched using FLDS <GO>
20:24:19 VICTOR LI : OK. Thank you. I will try to learn the DAPI
20:24:25 VICTOR LI : I have one more question.
20:25:24 VICTOR LI : How can I download the daily USD-denominated CDS prices since the beginning of 2022 for maturities ranging from 1 to 10 years for Russia
20:25:43 VICTOR LI : Could you please give me a formula as well
20:26:47 BLOOMBERG HELP DESK : Are you intending to do that for any specific CDS or all available ones?
20:27:37 VICTOR LI : I want to have all available CDS beginning of 2022
20:27:47 VICTOR LI : For Russia
20:28:45 BLOOMBERG HELP DESK : Please allow me a moment to look into this for you
20:29:13 VICTOR LI : Thank you, No hurry. I am waiting for your help
20:38:00 BLOOMBERG HELP DESK : Thank you for your understanding
20:38:15 VICTOR LI : Take your time ,please
20:41:29 BLOOMBERG HELP DESK : Thanks for holding. We can first type Russia CDS in the command line to find the ticker for each maturity and use that in =BDH("CRUSS1U5 Curncy","PX_LAST","20220101,"") to pull the historical price from 2022.
20:42:02 BLOOMBERG HELP DESK : However, at this moment I don't see we have active pricing source for Russia CDS on ALLQ so you might not be able to pull the current data,
20:43:10 VICTOR LI : Does it show the daily price before the Ukrain war (between Jan 1 to Feb 24 of 2022)
20:43:52 BLOOMBERG HELP DESK : =BDH("CRUSS1U5 BEST Curncy","PX_LAST","20220101","")
20:44:48 BLOOMBERG HELP DESK : You can try this alternative pricing source, BEST. The CMA pricing source, which is the more official one, will need extra subscription to be extracted in excel.
20:47:25 VICTOR LI : So the data I pull in excel by using your formula is from ALLQ, right
20:48:03 BLOOMBERG HELP DESK : Yes. ALLQ prints the latest quote, while the formula pulls the historical data like what HP <GO> does
20:48:17 VICTOR LI : What is the alternative pricing source, BEST or CMA
20:49:10 BLOOMBERG HELP DESK : BEST is a synthetic pricing source like a proxy. CMA is usually the official one people are referring to but you will need subscription from CMA to get that in excel.
20:51:24 VICTOR LI : Does my department  have subscription of CMA
20:53:24 BLOOMBERG HELP DESK : Does =BDP("IBOXUMAE CMAN Curncy","PX_LAST") give you data in excel? If yes, you have the subscription.
20:54:37 VICTOR LI : No data shows up
20:55:02 VICTOR LI : I used =BDH("CRUSS1U5 Curncy","PX_LAST","20220101,"") , which gave me a column of prices
20:55:25 VICTOR LI : I searched Russia CDS. It gave many CDS
20:56:01 VICTOR LI : The command you constructed is only one column and there is no CDS ticker (or name) information
20:56:29 BLOOMBERG HELP DESK : May I give you a call?
20:56:50 VICTOR LI : Sure. Give me 3 minutes, my phone is in my office. I will pick it up now
20:57:04 BLOOMBERG HELP DESK : Sure I will call when you are ready
20:58:16 VICTOR LI : I am ready now. 3303193278, victor lee
20:59:40 BLOOMBERG HELP DESK : Sorry the number wasn't picked up.
20:59:40 VICTOR LI : Pls call again
21:17:44 BLOOMBERG HELP DESK : Thanks for checking with us. Should you need further assistance, please reach us anytime and reference this query with H#1251619475. Have a good night!
21:17:56 BLOOMBERG HELP DESK : FLDS <GO> and HELP DAPI <GO> are both great resources for constructing formula. You can also find many relevant fields and syntax there.