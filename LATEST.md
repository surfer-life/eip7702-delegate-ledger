# Latest window

Blocks 26618497–26625696 (2026-12-13T02:59:47Z to 2026-12-14T03:02:23Z): 21509 type-4 transactions, 40926 authorizations, 285 targets.

Share of authorizations by grade: **unverified-source** 33.4%, **known-malicious** 29.9%, **verified-source** 23.9%, **forwards-incoming-eth** 7.3%, **flagged-by-research** 4.6%, **no-code** 0.9%, **verified-but-upgradeable** 0.0%, **evidence-missing** 0.0%, **verified-forwarder** 0.0%

Signed by 27311 distinct accounts. 347 of them signed for more than one target in the window and produced 6296 of the authorizations. Share of account–target pairs by grade: **verified-source** 32.9%, **unverified-source** 32.4%, **known-malicious** 31.2%, **forwards-incoming-eth** 2.4%, **no-code** 1.0%, **verified-but-upgradeable** 0.0%, **flagged-by-research** 0.0%, **evidence-missing** 0.0%, **verified-forwarder** 0.0%

| grade | delegate | name | authorizations | accounts | senders | nonce 0 | notes |
|---|---|---|---:|---:|---:|---:|---|
| known-malicious | `0xc43b6c6a43e5760a756a67756b2155c7fa735310` |  | 7034 | 7034 | 1 | 100% | Flagged as scam by Blockscout. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| known-malicious | `0xe6b97aa1490c93c28a14d86c13c9dc9c950643ed` | Poisoner | 5208 | 1705 | 1 | 35% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. |
| unverified-source | `0x0bcbff74764ca86325f0a3acfc3ded47f2e7f9be` |  | 5204 | 3473 | 1 | 65% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x55fb97cd4d083d1e990fc073b9ca1eb125f34b68` |  | 2156 | 1373 | 1 | 47% |  |
| flagged-by-research | `0x84d05511614272694d3a9cebe896514dbde51f40` | CrimeEnjoyor | 1855 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x333333320bb4a0345a7a102c49c72b37647aa088. In 1 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| forwards-incoming-eth | `0x8a67b5020ee254ef48e3b6a04927f39baf7e408a` |  | 1737 | 13 | 3 | 0% | 13 of the 13 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xcc04506d439d338bde8ebbb074f17a54b7673b95. |
| verified-source | `0xd2e28229f6f2c235e57de2ebc727025a1d0530fb` | Biz | 1511 | 1499 | 21 | 77% | 4 of the 1499 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x04ed22293ccc8763c6cbc6d005c4456c538338dd` |  | 1472 | 1052 | 1 | 71% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x000000009b1d0af20d8c6d0a44e162d11f9b8f00` | CaliburEntry | 1077 | 1049 | 27 | 91% | 5 of the 1049 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x0000fb7702036ff9f76044a501ac1aa74cbab16b` | UniversalGaslessDelegate | 1067 | 1058 | 56 | 90% |  |
| unverified-source | `0x2e623468c560072e91d7a94a1dcb2eefbdbe69cb` |  | 930 | 71 | 1 | 0% | 71 of the 71 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xe6cae83bde06e4c305530e199d7217f42808555b` | Simple7702Account | 923 | 905 | 29 | 69% | 3 of the 905 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xf12286e6f4f9970146ce5239f143b2c335e417a0` |  | 754 | 262 | 1 | 0% | 147 of the 262 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x34fff33dc9c0ead473a1878923b3858d8ed04dfb` |  | 730 | 497 | 1 | 10% |  |
| verified-source | `0xb94b392b61c16ddb7118849d4970570c07f75dd1` | Tangem7702GaslessExecutorL1 | 713 | 425 | 1 | 14% |  |
| verified-source | `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` | EIP7702StatelessDeleGator | 703 | 667 | 337 | 17% | 10 of the 667 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x67b743f3642f7cc863c823c6708708d039f65be2` | PackedPayoutWallet | 615 | 615 | 1 | 99% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x69007702764179f14f51cdce752f4f775d74e139` | SemiModularAccount7702 | 592 | 589 | 20 | 56% | 6 of the 589 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xedc8cef30ad8a6396653248471564f8cbacd1696` |  | 499 | 499 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x81fa00d1aec325e870b081f7f341ea23f2ea45d1` |  | 450 | 450 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` |  | 418 | 416 | 65 | 72% | 10 of the 416 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x7702cb554e6bfb442cb743a7df23154544a7176c` | EIP7702Proxy | 391 | 391 | 204 | 27% | 2 of the 391 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Marked as malicious on base, optimism (not Ethereum) in the Huang et al. (USENIX Security 2026) artifact. I have not checked whether the code at this address is the same there; treat this as a disagreement to look into, not a verdict. |
| no-code | `0x0000000000000000000000000000000000000000` |  | 363 | 279 | 107 | 1% | 92 of the 279 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Delegating to the zero address clears a delegation (revocation). |
| verified-source | `0x69e6bd1c4082403fc7917a61f6216552fc1a541d` | WalletCore | 348 | 339 | 15 | 78% | 1 of the 339 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x8332a5c2f00ab7e20c53210be2192aea7bdc77f0` |  | 310 | 193 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 179 of the 193 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x8863786bebe8eb9659df00b49f8f1eeec7e2c8c1. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| forwards-incoming-eth | `0x03a8a3ae0b496f6988f467798beb60bd3c81f4ac` |  | 275 | 196 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 196 of the 196 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x8863786bebe8eb9659df00b49f8f1eeec7e2c8c1. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| verified-source | `0x77021100bd87b7008e5e1989d0eb38555d0d0000` | SemiModularAccount7702 | 273 | 272 | 17 | 63% | 6 of the 272 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x1f74b4339990db761bc0168f20d294a3a141497e` | RelayAdapt7702 | 204 | 84 | 37 | 39% |  |
| forwards-incoming-eth | `0x2e13de8763a53a6af340930fadcad966ee79c845` |  | 202 | 94 | 59 | 2% | 28 of the 94 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63e2f0bf6966256dad9c590de0fb68acc81c1f51. |
| verified-source | `0xd6cedde84be40893d153be9d467cd6ad37875b28` | Kernel | 192 | 191 | 17 | 98% | 1 of the 191 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xca11bde05977b3631167028862be2a173976ca11` | Multicall3 | 186 | 186 | 2 | 1% |  |
| unverified-source | `0xff26b51fb5a6420453f362e26dc5e3d5adbfa208` |  | 157 | 157 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x6c35fbcf24e57e5aa2e3aa2ca82e052499d02cf8` | TokenPocketStatelessDelegator | 134 | 134 | 40 | 55% | 1 of the 134 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x293b175e89458db63c0e47d650ea4640b16d3792` |  | 120 | 11 | 1 | 5% | 2 of the 11 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4687239ed32da83ee49bd783094c80cea0a320d4. |
| unverified-source | `0x0f9fd457c12999245c2be5645ab61e10f787c72a` |  | 119 | 119 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x000000005c84f8fd50b21cac312528a64437030e` | CaliburEntry | 115 | 115 | 46 | 55% | 2 of the 115 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xcda3577ca7ef65f6b7201e9bd80375f5628d15f7` | Collector | 112 | 112 | 1 | 99% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x5328cb0accfb156354710d3d04452963a17af63e` |  | 111 | 111 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x24b576bc271823bf9c24be627b4363b9b00191e9` | HermesDelegateV1 | 108 | 108 | 13 | 88% |  |
| unverified-source | `0x000d4c8bd3fcf1d03535d14aa41e7ef560709627` |  | 102 | 99 | 3 | 3% | 17 of the 99 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x5ac4c3f3d60d9186baf971aa1bda7c3924adec4c` | Utila7702Delegate | 68 | 68 | 9 | 100% |  |
| forwards-incoming-eth | `0x60b82581a0f2ddbf0f2f3709365f9b9081b16eed` |  | 61 | 28 | 1 | 0% | 28 of the 28 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x269ba5e2d3c430c50178134652b3a948c8b9c307. |
| verified-source | `0x05ae73c5925d843864ae6f261f3175de2ebcd963` | RelayAdapt7702 | 60 | 60 | 12 | 92% | 1 of the 60 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0xdc78583d3bb386b055174a485aacfed52ce3d37a` |  | 59 | 43 | 1 | 5% | 23 of the 43 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x11d92f0bdbbe98094595991bf5d3214252fdb662. |
| unverified-source | `0x027f5eed8c0f8b9d8e68f60dc437175af7b52ff9` |  | 55 | 55 | 2 | 95% |  |
| verified-source | `0x79cd70284ed78fc78e459bdff06a06177f7375d9` | BatchCallAndSponsor | 55 | 55 | 2 | 98% |  |
| forwards-incoming-eth | `0x43af75a6d6630a3808f51f6bcb2bbf52f579d3c2` |  | 50 | 17 | 1 | 2% | 16 of the 17 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x16ce49ee37bc2c5b250619dd9266c7cdd0dd3e27. |
| unverified-source | `0x893b612461326a6deeac2dad5ff5cf03e114772f` |  | 44 | 44 | 1 | 5% | 1 of the 44 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x7785a22facd31db653ba4928f1d5b81d093f0b2f` | BasicSmartAccount | 43 | 21 | 4 | 26% |  |
| forwards-incoming-eth | `0xf48fb1a149d7aebba298b9217587e63732a95b8c` |  | 36 | 30 | 1 | 6% | 29 of the 30 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa1e9d613ccecf9d97a1961a5e8a59b3b07a16d0e. |
| forwards-incoming-eth | `0xc717a766414b3be024668257fb4b107ff6ab5772` |  | 32 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x8cf5c1649789782d5729e48d5952ffe5efea1f8a. |
| verified-source | `0x68556d641d419817b3a8ddc9418a84352c93fb95` | EIP7702Contract | 30 | 22 | 3 | 3% | 14 of the 22 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x955d84139e7621bc571b117d8eb5d28a4a222c6f` | TKGasDelegate | 30 | 30 | 24 | 93% |  |
| unverified-source | `0xb699735dc77b618c83d8ad23ddf0d238d371e0ea` |  | 30 | 30 | 1 | 0% |  |
| unverified-source | `0x3516d8db77e41319011f4265cd61e743e9b9822c` |  | 29 | 1 | 1 | 0% |  |
| verified-source | `0x612373d7003d694220f7800eeaf8e3924c0951d3` | CaliburEntry | 27 | 27 | 27 | 0% | 2 of the 27 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xf9b681edbe2260b5e508c78ad56878432cd548fc` | TransferDelegate | 27 | 27 | 2 | 100% | Verified on Blockscout but not found on Sourcify. |
| forwards-incoming-eth | `0xcd7b35a913dff15a364e4611d2db1cfcb179ae5b` |  | 27 | 6 | 1 | 4% | 5 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x07b26e3e228778b6c132b1cbaa9a716f72bbf05b. |
| unverified-source | `0x53347df5d2e3f3df9426a98a3054a5d5075d5144` |  | 25 | 18 | 1 | 0% | 7 of the 18 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x27bfd156c8c0df64e6a863c589dc9593ddac3ee2` |  | 23 | 21 | 1 | 22% |  |
| verified-source | `0xa34e1e389097409aa65ff374af50b402e4a8f5c3` | DfnsSmartAccount | 21 | 19 | 4 | 86% |  |
| verified-source | `0x8544e1d67ac134ce6642cd086cca98df3f0a4c3f` | Consent7702Account | 20 | 20 | 1 | 100% |  |
| verified-source | `0x9ed18ba902951c16c2299ac234921380743a0a67` | EIP7702AccountLogicV2 | 20 | 20 | 1 | 100% |  |
| unverified-source | `0x2fe8985f710efe2bf5f1c6e9035ef9f21eb0a6d4` |  | 18 | 8 | 1 | 0% | 8 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x0a24b848b27117581c1cb2c3002cd317e47694dd` |  | 18 | 13 | 1 | 6% | 8 of the 13 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x343ba89125228f99f3f8afaf8d52e5add227627b` |  | 16 | 4 | 4 | 0% |  |
| forwards-incoming-eth | `0x1bcc6b722dd35072823ea7f80b50442aaf57aac5` |  | 16 | 16 | 1 | 100% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa7c91c2911206de0d3054372d6af188fb11af07a. |
| verified-source | `0x5a7fc11397e9a8ad41bf10bf13f22b0a63f96f6d` | AmbireAccount7702 | 13 | 13 | 13 | 15% | 1 of the 13 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-but-upgradeable | `0x7c27e3aecbf42879b64d76f604dc3430f4886462` | EIP7702Proxy | 13 | 13 | 2 | 100% |  |
| verified-source | `0xe73d866b2acc6f93476a722ad2d26c89104d360b` | SimpleCustodySponsorV2 | 13 | 10 | 1 | 23% |  |
| unverified-source | `0xdc86dea6ee5a9d4df5b6f4ea8f469be4c1aebc3d` |  | 13 | 13 | 1 | 8% | 4 of the 13 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x535023ed14a1862444ec29d0fe07cf3092c73bc2` |  | 12 | 3 | 3 | 0% |  |
| unverified-source | `0x709a519eb51f7153b7560a4aa7033ee4ff45a907` |  | 12 | 12 | 1 | 100% |  |
| forwards-incoming-eth | `0x9be4602f79393b1e5fe22a1d9d796dbd58c13b22` |  | 12 | 11 | 1 | 0% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4865fa14f4188964906ff3f91904ac975259794a. |
| verified-source | `0xcc0c946eecf01a4bc76bc333ea74ceb04756f17b` | TokenPocketSimple7702Account | 11 | 11 | 8 | 36% |  |
| unverified-source | `0x7625a294313de5ef6598cbea9694f59ebfd105c4` |  | 11 | 10 | 1 | 0% | 8 of the 10 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x9a6bc2f56b9bbcb5a354d336dbda10ef8febd0ec` |  | 11 | 2 | 1 | 18% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x68b7f06d5e3b9a50b25430e4b8a01b5a83c2dc1a. |
| verified-source | `0xe40ccb2d94975c51bff0c004efdfd9b3a5796fa4` | SmartWalletEntry | 10 | 9 | 9 | 0% | 8 of the 9 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xad9cca330a131cd3bf3886db21d734ec60ab3076` | BatchCallAndSponsor | 9 | 9 | 1 | 100% |  |
| verified-source | `0x3e515544f8d8293b0a353e10ff3b7ca03b52f35b` | MinimalAccount | 9 | 9 | 1 | 100% |  |
| unverified-source | `0xda98669de7f4c4d5c2e41baf12574a67ecc25619` |  | 8 | 8 | 1 | 12% | 1 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x07241d6ae14a6605e12a5febc187885d91b40da0` |  | 8 | 7 | 7 | 0% |  |
| unverified-source | `0x08bf3aa11cf3063ae49c9383e74eb72b3329aa24` |  | 8 | 7 | 7 | 0% | 1 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x8773a2868e4e113381ec94c463d51479fb9a533f` |  | 8 | 8 | 1 | 0% | 4 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xf87f1a3d738b5d2b7fe7045870316f9fc2ee1488. |
| forwards-incoming-eth | `0x77f64403a328ffd675bc12e18bff559242a7f510` |  | 7 | 3 | 1 | 14% | 1 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xa61919b4591110c344b3c7fb231dcb4e2df10e8a. |
| unverified-source | `0x4eff4d390d89b2195fe3cb63b06731ae584a1375` |  | 7 | 7 | 1 | 100% |  |
| flagged-by-research | `0x6a690c2b94fa1f07668fcdc47cfe0cecb197c1b7` | Porwarder | 7 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x34bda329c6718d03ad3c423a03b20a23e4c4d95b` |  | 6 | 6 | 4 | 17% |  |
| unverified-source | `0x14eb85c766a24fa18a2008d9d2ba69344830e938` |  | 6 | 6 | 2 | 67% |  |
| verified-source | `0x2f5e05a65f25d7bec3d8f02a9689cdf43eccd3e6` | MerchantConsolidator | 6 | 6 | 1 | 17% | 3 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xb2fe786ec2584bac0217251cabc485e0b1116a9e` | AmbireAccount7702 | 5 | 5 | 4 | 80% |  |
| verified-source | `0xe2aad4ae4eda149d9eb8bc885529ef2ee04f62d7` | BatchCallAndSponsor | 5 | 5 | 3 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x3993dacd0ca1237820c3cccb9c112a86426c6430` |  | 5 | 5 | 1 | 80% |  |
| verified-source | `0x25b2e6fb74fe4a186f1b3f25b289439fcc80aaca` | Rescue | 5 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd334f6bcf97ca0ed2d8bd68affb81edafe342674` |  | 5 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xbff64ed6f97e06fc1220105cedef7eccb0c5036a` |  | 5 | 5 | 1 | 0% | 1 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x3c082ada03d40e3f8f81869f6189894f28d64dc6` |  | 4 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x1c6db07a3e01421f74f38e13172fed6ddd985c71` |  | 4 | 3 | 2 | 50% | 1 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xb55387309203aeabb56339da3c4c0fa3e7a04a96` | TransferContract | 4 | 4 | 1 | 100% |  |
| unverified-source | `0x575456fa1004eb5c6331cdbbf9f0e5acce5d87be` |  | 4 | 4 | 1 | 100% |  |
| unverified-source | `0xfe8abbd9847af7b02ff9a43eab797917f2140e3f` |  | 4 | 4 | 1 | 25% | 2 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x74f2b03fdec0e9cc35aac867c67bc938233088fd` |  | 4 | 4 | 1 | 100% |  |
| unverified-source | `0xe053be3c89d20f936a2fdec437ea11c0065281aa` |  | 4 | 4 | 4 | 0% | 2 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xfb1b8fb55d1aabeb96bc1c36a9754b28e46a8b6a` |  | 4 | 4 | 1 | 100% |  |
| unverified-source | `0xd086d522c3e4e5b5545aa4c420ab1670718bdfa6` |  | 4 | 4 | 1 | 100% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x4f577087064ea4b5cf294d44cfd56275d9d1ed18` |  | 4 | 2 | 1 | 25% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x000000004f43c49e93c970e84001853a70923b03` | Nexus | 4 | 4 | 1 | 100% |  |
| flagged-by-research | `0xb6da1852c218d74257593126fdfbd20f0bceb2a8` | Porwarder | 4 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x14f01bbaa1dcff8f12bfe1cd54b58a7ebe211b29` | BronAccount | 3 | 3 | 1 | 67% |  |
| unverified-source | `0xcaf44ef11914715356ea4fbe9c22f6e9c19be70b` |  | 3 | 3 | 3 | 0% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x3b7f030bb3b906e949452daf3259e632eed5ca97` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x0000000045f9cb4e30ebe34db156e9d32ced195c` |  | 3 | 3 | 3 | 0% |  |
| verified-source | `0xe3014e9ab2739adef234b3829c79128746160178` | Tangem7702GaslessExecutorL1 | 3 | 3 | 1 | 33% |  |
| forwards-incoming-eth | `0x92e0eff1046ba2c2de30eaa8bfdb18f558e01d20` |  | 3 | 3 | 1 | 100% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x3c286c8abf1c47944492b59370c954c65aa2a690. |
| unverified-source | `0xd208fcea4077cb1bfc7d4e7d3d45ae28de430c6b` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x72980245b606c242b84e0fd1bdce409c921f1137` |  | 3 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xeefba1c677f063c3b76b2a7d9b9387d114a77dd2. |
| unverified-source | `0x0f292e6c0998fe636fa0694545734319b078c815` |  | 3 | 2 | 1 | 0% | None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x2c3cbe3b2cf2015602045e9b4b0f180897b369c1` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x47e747f5e8cb5819c966292dd969d989ae9dea5e` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x9deaaf6795b941dfaa72e0ea3926711ccb0d50ec` |  | 2 | 2 | 2 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x183cb0f9b078827fc94820ff55b103dd6f75ac53` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x54e5515244d7c542a642fb0ffbb71228dfde9244. |
| unverified-source | `0x042b7c2b18823d494937f5e0279801cd5a8377c0` |  | 2 | 2 | 1 | 100% |  |
| verified-source | `0xd15dc5d9b8c5fc16c9ad9d6b4515f9a9aa78c560` | UDABatchExecutor | 2 | 2 | 1 | 100% |  |
| verified-source | `0xa2c6eb5f4095a19571a206f39612faadbbe702cf` | UxuySmartProxyV3 | 2 | 2 | 2 | 50% |  |
| verified-source | `0x8787da142f007e152614655d3101928d93f76dfd` | BatchCallDelegation | 2 | 2 | 1 | 50% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x4986579bcdd269b3f3c51eb0954114b2694afcf4` | UDABatchExecutor | 2 | 2 | 1 | 100% |  |
| unverified-source | `0x61f1bdc0028934a45c4d8864637248da6e0aed96` |  | 2 | 2 | 1 | 0% |  |
| unverified-source | `0x45e87d68ff89dd2bc7729a86e776af9393ebf845` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x4cd241e8d1510e30b2076397afc7508ae59c66c9` | Simple7702Account | 2 | 2 | 2 | 100% |  |
| forwards-incoming-eth | `0x3ae1f70cf6da80955936f5599d103fcf62162d10` | Reconstructed | 2 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x43b18f8fb488e30d524757d78da1438881d1aaaa. |
| verified-source | `0x3cf32d4d57e91e0a1c3658884040889dafbe5103` | RewardyDualEntryAccountV3 | 2 | 2 | 2 | 100% |  |
| unverified-source | `0x00000029850cd42a9d8549e3d789bee256f50e20` |  | 2 | 2 | 2 | 0% |  |
| unverified-source | `0xfe593c393bae5aa57c81a15c20810df99c40d70d` |  | 2 | 2 | 1 | 50% |  |
| unverified-source | `0x53e3ba12677c461939ef60c94abe33d8a833da10` |  | 2 | 2 | 1 | 50% |  |
| unverified-source | `0xc29982d94f0202dc38e32709fdc6a006e317667f` |  | 2 | 2 | 1 | 50% |  |
| unverified-source | `0xd3904eccb51e75e8e3b902dd81fe080d0759b295` |  | 2 | 2 | 1 | 50% |  |
| unverified-source | `0x80d95b9131883cbf4ec56ab7f2d96e23ae9a8b5c` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xdea763896588555170971c6677476b1bd29ee14b` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xe25746b0d27518e6f6219d44ab3cb42fb1d5adae` |  | 2 | 2 | 1 | 0% |  |
| unverified-source | `0x8d22eed9e46907b587a4fbf86e8e1bb96c53f7ce` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xbee567defb7ecd6c96a375b1f74cf2a894e7bff4` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xc4069ed3b92309b228682a1da37ab1cff819b757` |  | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xa58588fbff536471a529833eb7fb818d7287844f` | ETWallet | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1b7dc48837cab3a8c49d21ca85b565041522d7ff` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xca5475429bb2786645e8ad64fceed52bd2c8229c` |  | 1 | 1 | 1 | 100% |  |
| verified-source | `0xa644b40eb6991f888c4165a887c9c05421809431` | PeniwalletV12 | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa72fffb32d0ed42866a00eeefd698a846679547f` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xa4e5240e9c27473ce17014abb8bfe15f668a1109` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xadcb814812ca5d40d44d70917fb4cf945bf45b9f` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xf636158a8a5daad5a9d7e35d6a0f4d189a652d57` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x00000000a51ce3b898b509d2cbf852f25d08080e` | BatchDelegator | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x2dc70e330a42569e57fd68804e21c6a181e3a91a` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x18932afc8309c359a9bd90e484fd146cd4224fb8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xef40acdb728e0feabafb07ab89bd0cdc9d3d7fab` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x93f5722f9349e1f9e41588fe94582c5fe9379898` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xd2abfbc90c45397f1dd291e2e37989cd7b2a8a71` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x81e665a2d9099c726071566e0a2061db28e82701` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xb544282ddc2906de7f610e54e08e4f568997017f` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xab77f99a308e52adec555e75d1b5e10a1517a4d2` | BatchCallAndSponsor | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| evidence-missing | `0xb46deeb8014f9fb5e5d8409963500aec08aee3b1` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| evidence-missing | `0x00000005519d65a642b8eb855e08fde4c0f20c6f` |  | 1 | 1 | 1 | 0% |  |
| evidence-missing | `0x7b11c2d2e085fb963c69cad17877b9d72298ffa9` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x719577a206d657e8fd5fbd8102e17160b082927d` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x3b54a7fc4eeac6b9a1015277dc9bb3cd5559e067` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x988b3de48f5dd7c5999b3174572e2b2f71e61b25` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| evidence-missing | `0x35d48942a6f2bf138b37baa9bb33fb9cf46a04f2` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x75b1d7cda703e482d3116131546d5d39227c1eef` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x42587bf9980cfa00dedc4d1e530d36300a8a345f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe6b2a6da03ced5679d5a23d5608c5343cf3dde28` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x84949ad6b63e7f4c0c87cc870a70a735e6be93ae` |  | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xace5081c47510c85c4f78c6ec42f2b2351a3c7f2` | SupportETH | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x88b67b2ce608c2b9886bd55558934043602466d3` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x7e7890c3b26dcdd00acf7a016fe7ca4f887e658b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7377a02b49bed281710b1d80d12f2d4da4baa58b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4e26092c4849a3b5c8a7a680bb382aa5a93aea07` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x50af0b40e83a92cb5ee804c88670a1891dfdbf4d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x234c7a8e43e7aed5ab64e29e5013d05ad8d2de34` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x260b14eed940039ba19ee654b873d07588f29e92` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x08155bb572b4cc86d6bcb2d2f08d2c8c876e6c31` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x09b2fcb8bd90193f3a82c9a7f06ccf1d23707794` |  | 1 | 1 | 1 | 100% |  |
| forwards-incoming-eth | `0x51fa1cce1c8b11dd89a053544d02c71c275cdec8` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xd52573f6d4f68d8e7f8fe2ed50a1023c5f6fe82a. |
| verified-source | `0x3d965cfdda791589ccab955498d509f2f7e30b79` | Atlas | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x6ec61a6b098ba073f82da11c0cc99bbc266de185` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xfc28c385f4462aba88e62f95fda0e65229e883c7` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x7e6bc54553c5b2d83c03e115e9cf6c5f20b3be76` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x56607f0f6c59afc582b8553c6a6cec81522d4129` |  | 1 | 1 | 1 | 0% |  |
| verified-forwarder | `0x7e6cf01e1879e4f7cd451269c4bb2f00afe0ace3` | Simple7702Account | 1 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x0458e7e4d520353304cb149901738c8ed9bf6917` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x843469f223bad7ca390a8b6137c4f87955b97568` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x2d67f1ad2375249ce7f87dae2c0f105ac3e30b89` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xdd19eed97b6d55582fe51c6ea9172cb175b429ba` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x3404ce68cdbfce18c59f1e25976dad538e229faa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd6aa6a525a2e036bb03cb18734161e3bf0c066cc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x13e56968bb9ea85e7ecdd904194b54e899d2750a` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xdb9c6a08106c334583ed1a2c6067f5e588e6c67e` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0xb24043ebdc72ddc1923ec749cfbdfbeff3fc82f6` | HinkalWallet | 1 | 1 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x13e00e089f81ad9f36b655c9e9a07c6bf1489a5a` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x4911621a2e7c4cfe8a519ec52b5ff23ad0de05c3` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xbed30769a4e9f4df68c60f50272a0113d8721c49` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0b429d3b676234299cd06d6365539b59c8627ad1` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x3fd07cb4bfe77ec28267036702692acac8077074` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa003fe378199e3dad999e7334b423a5b9b7efbe7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe4a4759f993edb3011828a1a69b1e56361852ab7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5e06c78c51de8bfbfd9ec641b7b0198f8e8906e5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6481d682e0e795af529c79606d12fda2c37a2b84` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7226e5a1910beec1b0571583ae0fdf9fff2369d4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x51a6a19d7b2644fe0452ce0795b00d139fd50312` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe1028f813f031a5e498fa5d349567abd3a4cd11b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x73e0ddd616c79fec1fcc4b47a6097f80a0ef5831` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2ae4ffe3260b89cd2a57c9cc93b1f34449119f0b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x670c65075c3858b50e2060af7b955261f02d9ead` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xad84d342641e61b6c91b58dbc3749a8d6beffde3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf29542e540659afdc74a3a9596800f49457cb5c8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf0d52781285daccc2c6d4b2bda72688923c54988` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7a1b24197b58cde410b03bbba900fb644d75e697` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe2859a427336210c8dee76ab5d12255b45ce0ff6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x77bd53986fd227a17c2bb8fda6fc87cddd11ba0f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe28ab91f20d94475d6e51dd87ff9f54c08807e6e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe0fc1e64f570dbafa86864204fc9dc162d559c63` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x14ec42e6a9a7434e29a850d2acd9e3a577f275f7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd21ce03dfb86f8a73d677744c2562d627a4b5d85` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xddffc2ec50f56b95dc293ddc453b92b787556bbb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3cf5b314e8ec0f829a2a9cf6db4de15db19af4ee` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x605794f950f677e722dd5e7363df0c664579c797` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7aa6d6c6ccae7be2979826fe8935bc04cfa2d3e6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4da9dbeb007279da2fddb18aaaa1447decdb0a50` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x34f3bdc0a5b91a570a4c3681b0ab8d247ecb37c6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x584f376a09230a5997a96b6a06fa3fdef7c08d8d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7395a6ed1ab6eda51df2fbf300f35a29bb4721d0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbbd50532a297cca1bbe6eab3dbfb0956fe9fe461` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcacac22911850c00a09367c3f69d530b42fe6137` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x13bf6e6cd5b162e14422997c4b4920c6c6eab0d3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x273206eb5c83371bd241159d50f22ab76efb4d0d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xab92708ae5fa660a6f08a1f9202562f2f59abc48` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x945893f419da6ee8ded42918de2722b0eadf05de` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2350dde7cbf2a088deaa4ebf5bd55f0042ecd697` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb061a69ed7150ee4bd43b0b0d439a17838b97fc0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x29d87f1a8fa6231996582603d45a2721733eacc9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc963422526cbf6d5d54c8eaea5e3d167edc27ba6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x29b973e867f27693bfbe2379c700af7370deedad` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xca5343d6e71d60fe75e7415a7ad28911dff5375c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0c9eec53fd5bc828d18f70c717eacd7fe85530bf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbc845113fd3537607e679f4786ece4a11bd2072b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3d09b5b2789b4005f56e41a9b0a9f02e4804793c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x42e89ab190797e7288d12b0d10ae8e0c7e2b8169` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x955047344695e0b30753bd133b3d7885645bea79` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5039918006bfb180f95803841ce88cf15b67feb0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9b8d87972b847c0464ed4b71084610cff899aead` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf7f2d6b66e94cfc9146dd03d7834d43ee15ce8d2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfdb3eefde86547a5caf158d090b581c055dde532` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x845698c2bab91e71efefb9b52c23d2d4a4ebcd42` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0caf537c2f7e1d819a4019f19e3e06073ddaf30b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8a4206ad9e10bb13b97749d9b9c8fa5b876fa43d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x498d32d3daec5039f2a2b824ad6a2e51500cb880` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x35d3cab484a395a07878e20d0b219ce5d15ef247` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x94b051b611212d17964369dabecae89ca54e3db7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xded4101934678457c4cc2a91b006962f9586266f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x28738b482b0f0943f7d7cbef4c2cfcf38867f70e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1891a9f3cc83532dd553f931afdb7b174933bcb8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4534e7ceaddc7866408b20966ce2257100b91510` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2d25f02dac0fa3d22fd8777e7e0dc695a6615ca2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x369bfe1311cd9229b958dd12db7e5c4d214a7aaa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb2aebb1c508921b5e6bfe29d7146c90b35163ae4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb090fa3fad2f008462e963e1a44e0790d6b344b4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe45689eb12ba4df2a25db22a0797cb44466cb865` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2ed51e851bb303d17f716e27d6a84da6c1f3eb88` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xaab4bad031bfa72e0c89534bc93b4fa28d5f7751` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6ef5dbb099af4b32d3f7c20e8e5e84794d227278` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x299d7a9df91f1ff85ec1ad45c2426feb520484bb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x797609a388a2be80e4dd2815a1d40aee16b7aaf3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x33ee91844f3cc5995c96ef343e45121f634a7031` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x57968f0be294756eca8131f34931fc7f6e9f9f09` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x472433ed7cbea835a5d0a88ef11ea33704b8a51d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x71cc0d7b7ac30ddb6ed2730502cf5518d64cac4e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9d5405b388927b81f9fdb319b5d4884d0c8b6a97` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5768cff6d515ff719b128ff1cc506f4679940f03` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x32749e5a16ee4f51bb775af2c58eb2b650dc338a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe75be67f7f7b3c73e3574fd25e3a8d4aad24299d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb3f6d95d179741cacdd89d19127965c8bc1edabc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8ccb016209e4ee2ec8ca2ca7ed8441f905cdaffe` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xca804f2f59f44ee431c0b82ce229714b1531bcea` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0fd939ee0b8b1af4d8b67280543a5d08e59411e0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x485fe0a5ef7047db892e99133f6005aac2eb42a3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe27935ed1d364cb511bf98eaea22acfb96504d38` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb1273d6392440a7c966d5f4d15b0f4748b2eadd2` |  | 1 | 1 | 1 | 0% |  |
