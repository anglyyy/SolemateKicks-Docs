# Phase 0 file inventory

The input on disk was an expanded source tree. Paths below begin inside `Solemate-Clone/Solemate-Clone/`. Each row describes an individual supplied file. SHA-256 values fingerprint the bytes before repository cleanup.

The solution subtree contains 80 files. Its solution selects the nested project, which lists 30 C# compilation inputs. The sibling `.archify/` directory contributes 11 additional files, including an unrelated explainer ZIP. The separate analysis PDF in the workspace is 732,984 bytes and has SHA-256 `6EF13EAE9AFF31D6B3FD43C6E89BA4C12BE25F4A9D04263CF94900646C44EECB`.

| Supplied path | Role in the prototype | Bytes | SHA-256 |
|---|---|---:|---|
| `.archify/explainer-solemate-kicks-20261204-195554.zip` | Auxiliary explainer artifact | 615207 | `C1E007216A1B35ABA8AC0A76F8268E781A3C8B7FD8BB5F659492436D7561F1FD` |
| `.archify/explainer-solemate-kicks-20261204-195554/candidate.archify.md` | Auxiliary explainer artifact | 11741 | `9049114977EA33213908A7298F2FD65BB71E6E0B20B7120953405AFEBAB5565D` |
| `.archify/explainer-solemate-kicks-20261204-195554/solemate-kicks.delivery.json` | Auxiliary explainer artifact | 5540 | `0457CCD543BCCF7041691729B0D2889425FA0559E73DB709D374C462316BE233` |
| `.archify/explainer-solemate-kicks-20261204-195554/solemate-kicks.finalize-summary.json` | Auxiliary explainer artifact | 2277 | `4CE02F7E53675CEE80083DC5485D15BB44A8B12726E39F992FA52D8A5C023867` |
| `.archify/explainer-solemate-kicks-20261204-195554/solemate-kicks.finalize.json` | Auxiliary explainer artifact | 30929 | `768280C934BB7F8434FB988F44C28C8812E16DFD0CD3492BDFDF4AB79ABF364B` |
| `.archify/explainer-solemate-kicks-20261204-195554/solemate-kicks.html` | Auxiliary explainer artifact | 1360799 | `A05074042A32A51D48399A6A2AAB0D4DE702992DA3C755DA0FF2E2707486E02D` |
| `.archify/explainer-wave-plan-20261204-201441/candidate.archify.md` | Auxiliary explainer artifact | 10497 | `7485E0829D9236D381AA67D455F91178D37D091A4493282B611E41E6C1A480E9` |
| `.archify/explainer-wave-plan-20261204-201441/wave-plan.delivery.json` | Auxiliary explainer artifact | 3322 | `A25FA9E19BBD7B650FEBAA821557B603752D6069159728C68681C79DCE1CC125` |
| `.archify/explainer-wave-plan-20261204-201441/wave-plan.finalize-summary.json` | Auxiliary explainer artifact | 2282 | `6E1167CB5818117E0307A0F7FBF7B693FBDA458F01007BB3CC41F06ADC876663` |
| `.archify/explainer-wave-plan-20261204-201441/wave-plan.finalize.json` | Auxiliary explainer artifact | 20284 | `162C01E9230FE9D83C3DBFE812DA8EC9813B55A9FA3BC29FFC8FFB978DE2B429` |
| `.archify/explainer-wave-plan-20261204-201441/wave-plan.html` | Auxiliary explainer artifact | 1208043 | `79D7CFFE41CE6B30737192488D6581B83E00E092F9DCEEBC072FBE5B83652E9F` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/FileContentIndex/5bb79193-f2b0-4ff4-b03e-4992ac5bd861.vsidx` | Visual Studio cache or user state | 26270 | `3E85F4DE1B9529AA2B2D9CB953FA09C43E4C6A42A82D1479A468E4B3BCAB98B1` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/FileContentIndex/621a344f-ecdf-446f-b584-f2a81637032b.vsidx` | Visual Studio cache or user state | 20738 | `4AE30DD084F35BF14BEFC90CFA5699B1B85F5A6509C1E677E35BC5EDA50EF4C4` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/FileContentIndex/66372c0c-c4ee-4e80-990b-22ef69d9c7eb.vsidx` | Visual Studio cache or user state | 26612 | `8031992D1B208000CD45265A27692BFB64A31BA97BFF08BC26A90A56D176DE7C` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/FileContentIndex/759b88f9-7585-48d3-b72a-7d6173744985.vsidx` | Visual Studio cache or user state | 192315 | `4BB08F6EAC1521EF6B42FB9284DF5F8C79E499D89BACD2F986109C1A210FE38D` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/FileContentIndex/fcbf2c06-e4d1-474d-93df-2440a5b87a7d.vsidx` | Visual Studio cache or user state | 25221 | `4FFAC21F3FB3265CB290E371B6E9B53CA36BE1FCC123FC9936B3AE70070A5F56` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/v18/.suo` | Visual Studio cache or user state | 54784 | `850F4F9532E340A7ACBCC335581A297FD2A21CE678402B76BAA0CD1835EBAECE` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/v18/DocumentLayout.backup.json` | Visual Studio cache or user state | 5094 | `7BED29492FDD73ACAD14C05CB21CAB6FA97C2DBFDBD27AFA0F67AA0E558BEF3C` |
| `SolemateKicksDB/.vs/SolemateKicksDB.slnx/v18/DocumentLayout.json` | Visual Studio cache or user state | 3919 | `F80668DA717DED2BB58ACEE192D174DDA3173331A165F1DB952B5C647E17969C` |
| `SolemateKicksDB/obj/Debug/DesignTimeResolveAssemblyReferencesInput.cache` | Intermediate build artifact | 2402 | `A433D17DEDE5AB1E734BED00FB121FB759D805D961B2F5DE11A5FE804F178DA6` |
| `SolemateKicksDB/obj/Debug/SolemateKicksDB.csproj.AssemblyReference.cache` | Intermediate build artifact | 6778 | `96CD07A0B15D6439722D3A647A81D07D95775F3C4A18980885AD9005761F7C93` |
| `SolemateKicksDB/obj/Release/SolemateKicksDB.csproj.AssemblyReference.cache` | Intermediate build artifact | 6778 | `96CD07A0B15D6439722D3A647A81D07D95775F3C4A18980885AD9005761F7C93` |
| `SolemateKicksDB/SolemateKicksDB.csproj` | Stale outer project outside the solution project list | 4584 | `4862DE4C0E0EE3A6E7F0BC89C2F6D7D41B729AAFE815DCFA3E735662274539E8` |
| `SolemateKicksDB/SolemateKicksDB.slnx` | Solution entry point | 128 | `52C08340C3F96448C38CEBC68269D1CEB2713CEE70737DC6952E63E1AED1CE4B` |
| `SolemateKicksDB/SolemateKicksDB/.vs/SolemateKicksDB.csproj.dtbcache.json` | Visual Studio cache or user state | 5187 | `EC564FABF5D6E5F0BFACB3D0CF98492906C83340B24B267F56A3898401CDB663` |
| `SolemateKicksDB/SolemateKicksDB/App.config` | Runtime configuration | 520 | `3B97277BA016863151209DEC2D737E72BB4294228E49BC5A85ABFAD1800219D5` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/mscorlib.dll` | Supplied Debug output | 5495096 | `94715F6991E2B9DC7481532C05AA99E74A5FFF4EE147BE541BCA27F99E003FC7` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/normidna.nlp` | Supplied Debug output | 59342 | `157105A9940B35DC8F1800E0A14765B91513CD5906508FC7EC53A2B8D5038EE9` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/normnfc.nlp` | Supplied Debug output | 47076 | `9D2F2D92E8FDE1FD2D6EA45E3F62E4E174F2337F84B746CEB14C4BCFA2C71367` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/normnfd.nlp` | Supplied Debug output | 40566 | `90138996A68319099BCA2F0F3015A90B0E4300A49C071A04614A99EA9D3BCD91` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/normnfkc.nlp` | Supplied Debug output | 67808 | `C0958D6F476E55BE7458A55620F99826CBDDE3BF66DA94C6A5F7D08F88E77B60` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/normnfkd.nlp` | Supplied Debug output | 61718 | `A1BD4E75958CCC7BB8073651950F23C7115054A32FBDBEFE86F455A3480DBD9D` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/SolemateKicksDB.exe` | Supplied Debug output | 290304 | `D2C522EB4FB4B71325BA5D253B6DA3028BCC9E564776E69D392FCCDFB9D03A90` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/SolemateKicksDB.exe.config` | Supplied Debug output | 520 | `3B97277BA016863151209DEC2D737E72BB4294228E49BC5A85ABFAD1800219D5` |
| `SolemateKicksDB/SolemateKicksDB/bin/Debug/SolemateKicksDB.pdb` | Supplied Debug output | 761344 | `4D9F07F123AE894952E982B1A849B5A60D663F96DCB90B1F6CDC4F4263AF2B8D` |
| `SolemateKicksDB/SolemateKicksDB/Database/01_Requisition.sql` | Project Content item | 34372 | `0367A8BB0A22E62C51B9F8D12E7ABEB3B212D02E0B11F9FD6846945B30D01EDA` |
| `SolemateKicksDB/SolemateKicksDB/Database/02_Inventory.sql` | Project Content item | 13384 | `DAFA8C13C4F319ADE423CE5AC07254ADF77CE911E80228D42B81C4C27B65316E` |
| `SolemateKicksDB/SolemateKicksDB/Database/03_Purchasing.sql` | Project Content item | 58239 | `E0DD19E36C688601801E895773B9EBE14D9506D2A84E75AC133917EFF8AFA083` |
| `SolemateKicksDB/SolemateKicksDB/Database/04_Delivery.sql` | Project Content item | 35276 | `652B7008FBB6EF579399900D44974DE11397CC3FE7B9D855303CAB8BA38BA949` |
| `SolemateKicksDB/SolemateKicksDB/Database/Deliverservice.cs` | Uncompiled duplicate | 15240 | `3908421C37EE6AD4D44371FAB426116E9A2B9E3D538C9557EB7E9A62ED32AE71` |
| `SolemateKicksDB/SolemateKicksDB/Deliverservice.cs` | Compiled C# | 15241 | `B7E1D501A783E645C9D49225EF55DB693439868ED8E4C6C59CDA997EE408D396` |
| `SolemateKicksDB/SolemateKicksDB/Deliveryform.cs` | Compiled C# | 74482 | `5E0F1DB674E1F51DE27DDF37BFC158774049842DF0E37CB19F5A3DBE335AEAA9` |
| `SolemateKicksDB/SolemateKicksDB/Deliveryform.Designer.cs` | Compiled C# | 387 | `9F51CBB491D8205013A74EFCE119ABDB8F95A5E0944A3D448E3DFD37EC478071` |
| `SolemateKicksDB/SolemateKicksDB/Helper.cs` | Compiled C# | 5102 | `B32D75396CCE86275912C71F9B466E2612FFA2E506CEE2F094CE0440EF806A3C` |
| `SolemateKicksDB/SolemateKicksDB/InputDialog.cs` | Compiled C# | 3039 | `12FA059DD99C7559215BBCDF41CB337FE6EF807B109F3BBBDD6BC7AD57632DFB` |
| `SolemateKicksDB/SolemateKicksDB/InventoryForm.cs` | Compiled C# | 28536 | `14614173800A099DF96AD84AD593DCCF3331DC5E5637CA67A6C6784A38D53958` |
| `SolemateKicksDB/SolemateKicksDB/InventoryService.cs` | Compiled C# | 3174 | `AEA40E60635D53E373CC003FB08AFC1F220B023F4E8EE83AD999C44B4DD87738` |
| `SolemateKicksDB/SolemateKicksDB/LoginForm.cs` | Compiled C# | 5141 | `809F3EB4BD34A465DBF4133849FB05638EEBB67B9B9DDB8AAB6498E3B430C796` |
| `SolemateKicksDB/SolemateKicksDB/Mainform.cs` | Compiled C# | 43309 | `DA85F362BD75F7DCA167D99AC75ACFC26D4FE885E35C0FE3216F237DF98A85AF` |
| `SolemateKicksDB/SolemateKicksDB/NotificationsForm.cs` | Compiled C# | 4721 | `2F4A87CFFABDC22C1F681976443736C56DE649AA2C1F0407D511DF6AB5759539` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/.NETFramework,Version=v4.7.2.AssemblyAttributes.cs` | Intermediate build artifact | 214 | `621199557E90FB1661E401CC9A973163C850B4B7E65BBC8D100F67F6699EEF70` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/DesignTimeResolveAssemblyReferences.cache` | Intermediate build artifact | 364 | `3F56800AAF1EC842C7736031C9D6F3CB81E3DFB888FBC10B721948E473DDE149` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/DesignTimeResolveAssemblyReferencesInput.cache` | Intermediate build artifact | 2994 | `4FA7F4527CC68B281E81FBFAECFA45345FE8D645963270E36BE9A4F501D30051` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.csproj.AssemblyReference.cache` | Intermediate build artifact | 6778 | `96CD07A0B15D6439722D3A647A81D07D95775F3C4A18980885AD9005761F7C93` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.csproj.CoreCompileInputs.cache` | Intermediate build artifact | 66 | `809CC20800065CAD252F698BED1402E02F64B070DA98CA0B53FDC40D8F0D2ACD` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.csproj.FileListAbsolute.txt` | Intermediate build artifact | 3954 | `030370D8A4CE8DC9211FFA222F543E97F9710F912EF4126A5030F303F048B3A4` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.csproj.GenerateResource.cache` | Intermediate build artifact | 84 | `C968FCCE74368E0999C76CCDBC510DF15E03C3ECC599BAFC1160D9BBC02C8160` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.csprojResolveAssemblyReference.cache` | Intermediate build artifact | 174753 | `8977E0F94D940185F83895C82649FE9820BDE20D6C79748BFC01DA63A4AF34DF` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.exe` | Intermediate build artifact | 290304 | `D2C522EB4FB4B71325BA5D253B6DA3028BCC9E564776E69D392FCCDFB9D03A90` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.pdb` | Intermediate build artifact | 761344 | `4D9F07F123AE894952E982B1A849B5A60D663F96DCB90B1F6CDC4F4263AF2B8D` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/SolemateKicksDB.Properties.Resources.resources` | Intermediate build artifact | 180 | `E13ED2C59366D0EEA74863FD71A81F0CB977CCE1EDFDE304FC538690A4F6AC89` |
| `SolemateKicksDB/SolemateKicksDB/obj/Debug/TempPE/Solemate.designer.cs.dll` | Intermediate build artifact | 34304 | `5C445FEFAC4804320B2B305FC8455E4F2161BD5E088DFF9C91B9936F9459D7C7` |
| `SolemateKicksDB/SolemateKicksDB/obj/Release/SolemateKicksDB.csproj.AssemblyReference.cache` | Intermediate build artifact | 6778 | `96CD07A0B15D6439722D3A647A81D07D95775F3C4A18980885AD9005761F7C93` |
| `SolemateKicksDB/SolemateKicksDB/Paper.md` | Prototype notes | 4209 | `3DFFA1D0C4BA6889F40D1A1841532E55C81EEAFCE992CFBF2B540D132F75A609` |
| `SolemateKicksDB/SolemateKicksDB/PoDocument.cs` | Uncompiled alternative PO writer | 4926 | `EEA00ADF83A36696269991579DDDC656BD2273327B738E6E3712DEE4D6EE26D1` |
| `SolemateKicksDB/SolemateKicksDB/Program.cs` | Compiled C# | 1549 | `83DC427A18A431A3734D248C8E0371044B51E3477DED8BA2214FD34C52787448` |
| `SolemateKicksDB/SolemateKicksDB/Properties/AssemblyInfo.cs` | Compiled C# | 1274 | `5C777F45A2C48DB7A6FD0D168D52B0868AC87C49E00A63CC466EC64CFAB93657` |
| `SolemateKicksDB/SolemateKicksDB/Properties/Resources.Designer.cs` | Compiled C# | 2860 | `4D6A53531E4DBCAE3BFE46ADCE68B0EE1A4203B74BBBB3F2ADEEB3C39E82ECA2` |
| `SolemateKicksDB/SolemateKicksDB/Properties/Resources.resx` | Design-time mapping, settings or resources | 5612 | `66B5EBD1B0FC73F041BA669CE2184F6F471D5E3524EFA34CA31233E9F5395262` |
| `SolemateKicksDB/SolemateKicksDB/Properties/Settings.Designer.cs` | Compiled C# | 1742 | `A3B5123D3F6B8216CB5905D6518AD6F160F5829264BEB5C095919F95717AFD30` |
| `SolemateKicksDB/SolemateKicksDB/Properties/Settings.settings` | Design-time mapping, settings or resources | 1041 | `4DC855120AA928450F2033430B71F52B38004331B6533DBF46E67C613C18A9C0` |
| `SolemateKicksDB/SolemateKicksDB/PurchasingForm.cs` | Compiled C# | 39687 | `CDA263DD8AF3F00B950EAAC5A3FB55A76765DE009DC8BE625B09F4425A3F28F7` |
| `SolemateKicksDB/SolemateKicksDB/PurchasingForm.Designer.cs` | Compiled C# | 393 | `3C0BA9F95D23FB971538F5687993B13EDAD7BBAF2AC9353319502857D1F9B3FC` |
| `SolemateKicksDB/SolemateKicksDB/PurchasingService.cs` | Compiled C# | 20077 | `BEAF898A74291C36F904572A33ADEFB2D9377CF38DFB87E0461592E6DB8E8ED3` |
| `SolemateKicksDB/SolemateKicksDB/QuotationDialogs.cs` | Compiled C# | 14786 | `047CE6A8A3F900CEA98C2F3AAC451EAEE13B0EBF59CF8EAE9CC835C568E8F5D5` |
| `SolemateKicksDB/SolemateKicksDB/QuotationsPanel.cs` | Compiled C# | 20530 | `8732EF9F2BB30022BE1F46B4E094DE9611211B92281FF49A88CC8906D1416CF8` |
| `SolemateKicksDB/SolemateKicksDB/RequisitionForm.cs` | Compiled C# | 28013 | `739E30EBA4175A7A562A07F468BD3622CF32916FF92B667D2204095AF8336995` |
| `SolemateKicksDB/SolemateKicksDB/Requisitionreviewdialog.cs` | Compiled C# | 20401 | `02A1C6AB225EFC32385CF0A4ADEBCD31E529FFDF528F534C9953BF169FCB5657` |
| `SolemateKicksDB/SolemateKicksDB/RequisitionService.cs` | Compiled C# | 11282 | `9B97560374AE98EFAF72F5D8ED12515A2177F309B179C42E70BC7A4F205E385C` |
| `SolemateKicksDB/SolemateKicksDB/SalesForm.cs` | Compiled C# | 22175 | `7638CD3B170756A7A558F17E7C75BE7929175A17FD48C4313D3922DB30E89F34` |
| `SolemateKicksDB/SolemateKicksDB/SalesService.cs` | Compiled C# | 3590 | `809150600B242F3DAB11A3D7D94E4733DC74B198561BD335220288B843F87EDB` |
| `SolemateKicksDB/SolemateKicksDB/Solemate.cs` | Compiled C# | 82 | `E916FF0D6D9F44105DC561FBCCA9B1EB16ECC08A5D302991B219D99626C72145` |
| `SolemateKicksDB/SolemateKicksDB/Solemate.dbml` | Design-time mapping, settings or resources | 15287 | `5B68D28943B21BB17A22E75235B0F2A399FAAA37286404FA5D2217C614400038` |
| `SolemateKicksDB/SolemateKicksDB/Solemate.dbml.layout` | Design-time mapping, settings or resources | 4823 | `E2D0896BCD0A3BB14D95CCC20099C0671DCC0659F18F969E760857DE8953F600` |
| `SolemateKicksDB/SolemateKicksDB/Solemate.designer.cs` | Compiled C# | 62544 | `750DE743BDB59F13979D9EF32F77C0F8F258FEDAD17C214BF948C5331FFE8A38` |
| `SolemateKicksDB/SolemateKicksDB/SolemateKicksDB.csproj` | Active project | 6065 | `C0BFF92655F9DC195C29FCD32988AC6B00C6802704FFEF52C2EE5CFCE8224A6A` |
| `SolemateKicksDB/SolemateKicksDB/SolemateKicksDB.csproj.user` | Per-user project state | 228 | `4124B8261DDE548F692C30EEEFE5591EFA2AB6F28FB9CBD9DC3AEBFD2732FACF` |
| `SolemateKicksDB/SolemateKicksDB/SupplierRequest.cs` | Compiled C# | 13750 | `6105FA75C836AC29B2EADE1DBCF4FA4BBE4A6BEEA0E95D341DF6B26B3CBF2DF8` |
| `SolemateKicksDB/SolemateKicksDB/SuppliersPanel.cs` | Compiled C# | 11631 | `EFCBE73301178D33D2B5F60E9037555AECC9D0A59898CFF2B9C804B290B265B3` |
| `SolemateKicksDB/SolemateKicksDB/Theme.cs` | Compiled C# | 25162 | `B6350053189305DCF1D85C2FDFEBB35769514F61F2937EB1C5012A9290CC282F` |
| `SolemateKicksDB/SolemateKicksDB/ViewModels.cs` | Compiled C# | 4145 | `316007EE9285C450B3D9F69E511E124AD853B06A253E43578739E00F8217EE29` |
