# Latest window

Blocks 26560947–26568146 (2026-12-05T02:21:23Z to 2026-12-06T02:24:35Z): 18945 type-4 transactions, 37981 authorizations, 329 targets.

Share of authorizations by grade: **verified-source** 43.8%, **unverified-source** 31.4%, **known-malicious** 16.0%, **forwards-incoming-eth** 7.6%, **flagged-by-research** 0.8%, **no-code** 0.4%, **verified-but-upgradeable** 0.0%

Signed by 30074 distinct accounts. 1797 of them signed for more than one target in the window and produced 5685 of the authorizations. Share of account–target pairs by grade: **verified-source** 47.7%, **unverified-source** 32.2%, **known-malicious** 12.8%, **forwards-incoming-eth** 6.8%, **no-code** 0.4%, **verified-but-upgradeable** 0.1%, **flagged-by-research** 0.0%

| grade | delegate | name | authorizations | accounts | senders | nonce 0 | notes |
|---|---|---|---:|---:|---:|---:|---|
| unverified-source | `0x64a396cece4fac52d7849579ca5936c8b0408cfe` |  | 6249 | 6248 | 1 | 3% | 1558 of the 6248 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| known-malicious | `0xe6b97aa1490c93c28a14d86c13c9dc9c950643ed` | Poisoner | 5543 | 3615 | 1 | 66% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x67b743f3642f7cc863c823c6708708d039f65be2` | PackedPayoutWallet | 3434 | 3434 | 1 | 97% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x0000fb7702036ff9f76044a501ac1aa74cbab16b` | UniversalGaslessDelegate | 2811 | 2444 | 64 | 76% |  |
| unverified-source | `0x7bafbc8c81159fddf5e1b825d7ba88de0007e40a` |  | 2267 | 1908 | 1 | 85% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0xd2e28229f6f2c235e57de2ebc727025a1d0530fb` | Biz | 2219 | 2199 | 21 | 68% | 4 of the 2199 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x8332a5c2f00ab7e20c53210be2192aea7bdc77f0` |  | 1674 | 1626 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 1621 of the 1626 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63a3aaba7b12573ff0a68a45b56eeea5508c4dbf. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| verified-source | `0xb94b392b61c16ddb7118849d4970570c07f75dd1` | Tangem7702GaslessExecutorL1 | 1476 | 856 | 1 | 11% |  |
| verified-source | `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` | EIP7702StatelessDeleGator | 1406 | 1367 | 725 | 13% | 18 of the 1367 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x34fff33dc9c0ead473a1878923b3858d8ed04dfb` |  | 981 | 680 | 1 | 9% |  |
| verified-source | `0x69007702764179f14f51cdce752f4f775d74e139` | SemiModularAccount7702 | 859 | 859 | 27 | 46% | 12 of the 859 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xe6cae83bde06e4c305530e199d7217f42808555b` | Simple7702Account | 788 | 784 | 27 | 94% | 1 of the 784 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x7702cb554e6bfb442cb743a7df23154544a7176c` | EIP7702Proxy | 682 | 678 | 449 | 19% | 6 of the 678 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Marked as malicious on base, optimism (not Ethereum) in the Huang et al. (USENIX Security 2026) artifact. I have not checked whether the code at this address is the same there; treat this as a disagreement to look into, not a verdict. |
| verified-source | `0x000000009b1d0af20d8c6d0a44e162d11f9b8f00` | CaliburEntry | 594 | 576 | 27 | 87% | 3 of the 576 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x69e6bd1c4082403fc7917a61f6216552fc1a541d` | WalletCore | 570 | 553 | 15 | 69% | 4 of the 553 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x2e623468c560072e91d7a94a1dcb2eefbdbe69cb` |  | 555 | 32 | 1 | 0% | 32 of the 32 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| known-malicious | `0xc43b6c6a43e5760a756a67756b2155c7fa735310` |  | 492 | 492 | 1 | 100% | Flagged as scam by Blockscout. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` |  | 428 | 421 | 71 | 69% | 3 of the 421 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x8a67b5020ee254ef48e3b6a04927f39baf7e408a` |  | 324 | 14 | 6 | 0% | 14 of the 14 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xcc04506d439d338bde8ebbb074f17a54b7673b95. |
| flagged-by-research | `0x84d05511614272694d3a9cebe896514dbde51f40` | CrimeEnjoyor | 284 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x333333320bb4a0345a7a102c49c72b37647aa088. In 2 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| verified-source | `0xd6cedde84be40893d153be9d467cd6ad37875b28` | Kernel | 253 | 241 | 25 | 74% | 5 of the 241 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x7785a22facd31db653ba4928f1d5b81d093f0b2f` | BasicSmartAccount | 234 | 93 | 4 | 8% |  |
| unverified-source | `0x0f9fd457c12999245c2be5645ab61e10f787c72a` |  | 227 | 227 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x000000005c84f8fd50b21cac312528a64437030e` | CaliburEntry | 210 | 208 | 107 | 40% |  |
| forwards-incoming-eth | `0x03a8a3ae0b496f6988f467798beb60bd3c81f4ac` |  | 196 | 169 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 169 of the 169 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x8863786bebe8eb9659df00b49f8f1eeec7e2c8c1. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| verified-source | `0xcda3577ca7ef65f6b7201e9bd80375f5628d15f7` | Collector | 174 | 174 | 1 | 97% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x4049d89f5c83a76aff4a1ddffc504da5e0597bff` |  | 169 | 126 | 1 | 0% | 126 of the 126 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa1b1444fdc5a78961b5288b37a517d489e26a4da. |
| verified-source | `0x77021100bd87b7008e5e1989d0eb38555d0d0000` | SemiModularAccount7702 | 167 | 161 | 13 | 65% | 7 of the 161 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xf12286e6f4f9970146ce5239f143b2c335e417a0` |  | 161 | 30 | 1 | 0% | 26 of the 30 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xff26b51fb5a6420453f362e26dc5e3d5adbfa208` |  | 157 | 157 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| no-code | `0x0000000000000000000000000000000000000000` |  | 141 | 116 | 83 | 2% | 70 of the 116 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Delegating to the zero address clears a delegation (revocation). |
| forwards-incoming-eth | `0x2e13de8763a53a6af340930fadcad966ee79c845` |  | 140 | 43 | 18 | 1% | 20 of the 43 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63e2f0bf6966256dad9c590de0fb68acc81c1f51. |
| verified-source | `0x1f74b4339990db761bc0168f20d294a3a141497e` | RelayAdapt7702 | 129 | 124 | 50 | 91% |  |
| forwards-incoming-eth | `0x293b175e89458db63c0e47d650ea4640b16d3792` |  | 120 | 12 | 1 | 5% | 3 of the 12 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4687239ed32da83ee49bd783094c80cea0a320d4. |
| verified-source | `0x24b576bc271823bf9c24be627b4363b9b00191e9` | HermesDelegateV1 | 108 | 108 | 13 | 82% |  |
| forwards-incoming-eth | `0xb217bf1b73ca9868ae69e08a957196f4674a98d5` |  | 95 | 74 | 1 | 69% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. 24 of the 74 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4cd5b813e89b6bbbd79a1c95c56b57b07cde5cf3. |
| unverified-source | `0x8c279d3dfcfb1d2f002d13013ff241092e80d536` |  | 86 | 86 | 1 | 0% | None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x027f5eed8c0f8b9d8e68f60dc437175af7b52ff9` |  | 69 | 69 | 2 | 93% |  |
| verified-source | `0x6c35fbcf24e57e5aa2e3aa2ca82e052499d02cf8` | TokenPocketStatelessDelegator | 66 | 66 | 48 | 27% | 4 of the 66 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x5328cb0accfb156354710d3d04452963a17af63e` |  | 61 | 60 | 1 | 98% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0xe25746b0d27518e6f6219d44ab3cb42fb1d5adae` |  | 55 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x31c934f4db134d3110e963044836d7a89609b783` | CTOCDelegate | 49 | 49 | 1 | 71% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0xdc78583d3bb386b055174a485aacfed52ce3d37a` |  | 44 | 36 | 2 | 0% | 26 of the 36 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x11d92f0bdbbe98094595991bf5d3214252fdb662. |
| forwards-incoming-eth | `0x60b82581a0f2ddbf0f2f3709365f9b9081b16eed` |  | 41 | 20 | 1 | 0% | 20 of the 20 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x269ba5e2d3c430c50178134652b3a948c8b9c307. |
| verified-source | `0x612373d7003d694220f7800eeaf8e3924c0951d3` | CaliburEntry | 35 | 34 | 34 | 0% | 3 of the 34 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| known-malicious | `0xcf132170921ef4c4cd95dc7a5d936263dc3273fe` | Poisoner | 35 | 35 | 1 | 100% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x4eff4d390d89b2195fe3cb63b06731ae584a1375` |  | 34 | 34 | 9 | 100% |  |
| unverified-source | `0x502698d96cd9218c3b49e43ec36bb8e90369807c` |  | 34 | 34 | 1 | 18% | 24 of the 34 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x05ae73c5925d843864ae6f261f3175de2ebcd963` | RelayAdapt7702 | 33 | 33 | 9 | 82% |  |
| verified-source | `0x5ac4c3f3d60d9186baf971aa1bda7c3924adec4c` | Utila7702Delegate | 32 | 32 | 7 | 84% |  |
| verified-source | `0xf9b681edbe2260b5e508c78ad56878432cd548fc` | TransferDelegate | 28 | 28 | 2 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x955d84139e7621bc571b117d8eb5d28a4a222c6f` | TKGasDelegate | 27 | 27 | 27 | 81% |  |
| verified-source | `0xa34e1e389097409aa65ff374af50b402e4a8f5c3` | DfnsSmartAccount | 27 | 27 | 7 | 85% |  |
| unverified-source | `0x6c87436ed3c00121152852a4eae3875d294b6b10` |  | 27 | 25 | 1 | 0% | 25 of the 25 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xe40ccb2d94975c51bff0c004efdfd9b3a5796fa4` | SmartWalletEntry | 25 | 24 | 24 | 0% | 11 of the 24 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x27bfd156c8c0df64e6a863c589dc9593ddac3ee2` |  | 25 | 22 | 1 | 16% |  |
| unverified-source | `0x33f0c2f0f2377df77349bf2818c88123fcc645dc` |  | 22 | 1 | 1 | 0% |  |
| verified-source | `0x3e515544f8d8293b0a353e10ff3b7ca03b52f35b` | MinimalAccount | 22 | 22 | 1 | 100% |  |
| unverified-source | `0x535023ed14a1862444ec29d0fe07cf3092c73bc2` |  | 22 | 5 | 5 | 0% |  |
| unverified-source | `0xbff64ed6f97e06fc1220105cedef7eccb0c5036a` |  | 22 | 22 | 1 | 0% | 1 of the 22 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x23617e59a5925b2a4bf75d73ff6711cd0b29de85` | UniversalRouter | 22 | 22 | 1 | 0% | None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x3516d8db77e41319011f4265cd61e743e9b9822c` |  | 20 | 1 | 1 | 0% |  |
| flagged-by-research | `0xb6da1852c218d74257593126fdfbd20f0bceb2a8` | Porwarder | 20 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x79cd70284ed78fc78e459bdff06a06177f7375d9` | BatchCallAndSponsor | 19 | 19 | 3 | 84% |  |
| verified-but-upgradeable | `0x7c27e3aecbf42879b64d76f604dc3430f4886462` | EIP7702Proxy | 17 | 17 | 2 | 100% |  |
| unverified-source | `0xc3564e2095885bd4c5dde9a3691c9bec9387fd3a` |  | 17 | 2 | 1 | 6% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0xaaac4bd7d8bdc080beda8546658867cd45642629` |  | 16 | 16 | 1 | 12% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xf87f1a3d738b5d2b7fe7045870316f9fc2ee1488. |
| unverified-source | `0x07241d6ae14a6605e12a5febc187885d91b40da0` |  | 15 | 14 | 14 | 0% |  |
| verified-source | `0xad9cca330a131cd3bf3886db21d734ec60ab3076` | BatchCallAndSponsor | 15 | 15 | 1 | 100% |  |
| forwards-incoming-eth | `0xcd7b35a913dff15a364e4611d2db1cfcb179ae5b` |  | 14 | 5 | 1 | 7% | 4 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x07b26e3e228778b6c132b1cbaa9a716f72bbf05b. |
| unverified-source | `0xc1c1e18accec66ce640633d638102b3efba4d596` |  | 14 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x00000000a51ce3b898b509d2cbf852f25d08080e` | BatchDelegator | 13 | 9 | 1 | 0% | 9 of the 9 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x5a7fc11397e9a8ad41bf10bf13f22b0a63f96f6d` | AmbireAccount7702 | 13 | 13 | 12 | 15% |  |
| unverified-source | `0x54bf93ee1a08af3c90c1cf9973d6e95be9ef65d7` |  | 12 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x8e13000d307c02dfef9c5c2d23f92a90824c918a` |  | 11 | 11 | 1 | 0% | 11 of the 11 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xe73d866b2acc6f93476a722ad2d26c89104d360b` | SimpleCustodySponsorV2 | 11 | 11 | 1 | 27% |  |
| unverified-source | `0xda98669de7f4c4d5c2e41baf12574a67ecc25619` |  | 10 | 6 | 1 | 20% | 2 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x00000000002da3a265e6718f233b00f26bd38ef0` |  | 10 | 9 | 1 | 10% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x0000000000f86140fb3a04391fd7da52bbc5e35f. |
| unverified-source | `0x2216e3cfaa3686ce91ccc8bfa3291815507de120` |  | 10 | 10 | 1 | 100% |  |
| verified-source | `0xe2aad4ae4eda149d9eb8bc885529ef2ee04f62d7` | BatchCallAndSponsor | 9 | 9 | 3 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0xcc0c946eecf01a4bc76bc333ea74ceb04756f17b` | TokenPocketSimple7702Account | 9 | 9 | 9 | 22% |  |
| verified-source | `0xb55387309203aeabb56339da3c4c0fa3e7a04a96` | TransferContract | 9 | 9 | 1 | 100% |  |
| unverified-source | `0x465e14a1335d7bfb54e68e587ead88483481d1d4` |  | 9 | 9 | 1 | 22% | 9 of the 9 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x68556d641d419817b3a8ddc9418a84352c93fb95` | EIP7702Contract | 9 | 9 | 2 | 56% | 1 of the 9 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xdf34fcc6b9b375e79d37afde2eb298e484a9205e` |  | 9 | 9 | 1 | 0% | 9 of the 9 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x86485b8eed03bd710bf243982392dc61f3257785` |  | 9 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x8544e1d67ac134ce6642cd086cca98df3f0a4c3f` | Consent7702Account | 9 | 9 | 1 | 100% |  |
| verified-source | `0xb2fe786ec2584bac0217251cabc485e0b1116a9e` | AmbireAccount7702 | 8 | 8 | 8 | 0% | 1 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xd263b71ecf235da7d52fb5d8538db69ab5f702bb` |  | 7 | 7 | 1 | 86% | 7 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 7 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x1bcc6b722dd35072823ea7f80b50442aaf57aac5` |  | 7 | 7 | 1 | 100% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa7c91c2911206de0d3054372d6af188fb11af07a. |
| unverified-source | `0x28d4d58e1396fe888fa50c7e11ee598687a403ee` |  | 7 | 4 | 1 | 0% |  |
| unverified-source | `0xf7f2d6b66e94cfc9146dd03d7834d43ee15ce8d2` |  | 7 | 1 | 1 | 0% |  |
| verified-source | `0x2f5e05a65f25d7bec3d8f02a9689cdf43eccd3e6` | MerchantConsolidator | 6 | 6 | 1 | 33% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xa2c6eb5f4095a19571a206f39612faadbbe702cf` | UxuySmartProxyV3 | 6 | 6 | 6 | 100% |  |
| unverified-source | `0x64f7b353a419323d536b1382921fa10816c5b006` |  | 6 | 2 | 1 | 17% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xdc86dea6ee5a9d4df5b6f4ea8f469be4c1aebc3d` |  | 6 | 6 | 1 | 0% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xfe593c393bae5aa57c81a15c20810df99c40d70d` |  | 6 | 6 | 1 | 0% | 1 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x80d95b9131883cbf4ec56ab7f2d96e23ae9a8b5c` |  | 6 | 6 | 1 | 100% |  |
| unverified-source | `0x575456fa1004eb5c6331cdbbf9f0e5acce5d87be` |  | 5 | 5 | 1 | 100% |  |
| unverified-source | `0x08bf3aa11cf3063ae49c9383e74eb72b3329aa24` |  | 5 | 3 | 3 | 0% | 1 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0xc92281bf741eeaabf8e521f875a7025aec40e58c` |  | 5 | 5 | 1 | 0% | 4 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xc1039cc85bb9251d5168a689a1a1b9babd9c9f23. |
| unverified-source | `0x3b7f030bb3b906e949452daf3259e632eed5ca97` |  | 5 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x74f2b03fdec0e9cc35aac867c67bc938233088fd` |  | 5 | 5 | 1 | 100% |  |
| forwards-incoming-eth | `0x399fbfea9fce84e57976c5c57d6ce7725a7f96f4` |  | 5 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xf37a277d125f8d5b690f2078dd97bbc9aac1ad4c. |
| forwards-incoming-eth | `0x8773a2868e4e113381ec94c463d51479fb9a533f` |  | 5 | 5 | 1 | 0% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xf87f1a3d738b5d2b7fe7045870316f9fc2ee1488. |
| verified-source | `0x0909babe99b0a5f8c1fbfcd5e2510e6c15082c53` | CaliburEntry | 5 | 5 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xd208fcea4077cb1bfc7d4e7d3d45ae28de430c6b` |  | 4 | 3 | 1 | 25% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x14f01bbaa1dcff8f12bfe1cd54b58a7ebe211b29` | BronAccount | 4 | 4 | 1 | 50% |  |
| verified-source | `0xc3c89ff8589644332c916d9c6ec2883eb69d44e5` | FixedOwnerCollectProxy | 4 | 4 | 1 | 0% |  |
| unverified-source | `0xc29982d94f0202dc38e32709fdc6a006e317667f` |  | 4 | 4 | 1 | 75% | 1 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xdfcf191d5c948af5e1a641eaf1ea1eaedaa15ce0` |  | 4 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xa18f2bcf68d487bc8cb3a112276359dfc49ec247` |  | 3 | 2 | 1 | 0% |  |
| unverified-source | `0x14eb85c766a24fa18a2008d9d2ba69344830e938` |  | 3 | 3 | 3 | 33% |  |
| verified-source | `0xace5081c47510c85c4f78c6ec42f2b2351a3c7f2` | SupportETH | 3 | 3 | 1 | 67% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x3940c77f7d5a6dc927513e5b43b436bfc98aca1c` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x53e3ba12677c461939ef60c94abe33d8a833da10` |  | 3 | 3 | 1 | 100% |  |
| forwards-incoming-eth | `0x92e0eff1046ba2c2de30eaa8bfdb18f558e01d20` |  | 3 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x3c286c8abf1c47944492b59370c954c65aa2a690. |
| forwards-incoming-eth | `0x747c583e802561f6e97192a0b6a8699f41787cd7` |  | 3 | 3 | 1 | 100% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x214527bc377746b51ea227ffb912f7e6e1baabe0. |
| no-code | `0x62cae2af5898f1617b7f3b2e720f2e625f7d09fe` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Delegating to the zero address clears a delegation (revocation). |
| unverified-source | `0xe665e76a198b166e3cf89e7b95942509623b4b40` |  | 3 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x3ae1f70cf6da80955936f5599d103fcf62162d10` | Reconstructed | 3 | 3 | 1 | 67% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x43b18f8fb488e30d524757d78da1438881d1aaaa. |
| unverified-source | `0x2c3cbe3b2cf2015602045e9b4b0f180897b369c1` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x057c92bd351f01573d6ca9dfe23035f1b7aa9147` | FrxSocialAccount | 2 | 2 | 1 | 100% |  |
| no-code | `0x000000000000000000000000000000000000dead` |  | 2 | 1 | 1 | 0% | Delegating to the zero address clears a delegation (revocation). |
| verified-source | `0xe3014e9ab2739adef234b3829c79128746160178` | Tangem7702GaslessExecutorL1 | 2 | 2 | 1 | 50% |  |
| unverified-source | `0x8d22eed9e46907b587a4fbf86e8e1bb96c53f7ce` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x4f577087064ea4b5cf294d44cfd56275d9d1ed18` |  | 2 | 2 | 1 | 50% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x81e665a2d9099c726071566e0a2061db28e82701` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xfb1b8fb55d1aabeb96bc1c36a9754b28e46a8b6a` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xbee567defb7ecd6c96a375b1f74cf2a894e7bff4` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x00000000228a69a77a83bba0d354505b8d17dc65` |  | 2 | 2 | 2 | 50% |  |
| forwards-incoming-eth | `0x77f64403a328ffd675bc12e18bff559242a7f510` |  | 2 | 2 | 1 | 50% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xa61919b4591110c344b3c7fb231dcb4e2df10e8a. |
| verified-source | `0xb24043ebdc72ddc1923ec749cfbdfbeff3fc82f6` | HinkalWallet | 2 | 2 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x13e00e089f81ad9f36b655c9e9a07c6bf1489a5a` |  | 2 | 2 | 2 | 100% |  |
| verified-source | `0x000000004f43c49e93c970e84001853a70923b03` | Nexus | 2 | 2 | 1 | 100% |  |
| verified-source | `0x9c34ac9479ea7b9f5df8525ff5ed98363057a87e` | Crime | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x32ecfd6b17e48b760714a76a4155cca1e82daf1a` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x3e2b1f7c601300bd2a3c9a70edb1bbbf245cace0` | EOAForwarderPassive | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x91b9c0665f1ba16f8f2b53628daf76dd20c2a799` |  | 2 | 2 | 2 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x079596b325d8d3b776ab304eb4b3ffe993a3abe9` | Contract | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xfe1247839daa68cefbf3602c5d8c51b3d72a253f` |  | 2 | 2 | 2 | 0% |  |
| unverified-source | `0x61e39ef1beefb499ccfeba8def98c6bde36b3ac6` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x343ba89125228f99f3f8afaf8d52e5add227627b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfcb300a73fd69d51afb76b3408f47576a8e7bda1` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x80296ff8d1ed46f8e3c7992664d13b833504c2bb` | WalletCore | 1 | 1 | 1 | 0% |  |
| verified-source | `0x939743e3d48eb541317b2c6ad862f5283899023b` | CkSweeperAttested | 1 | 1 | 1 | 100% |  |
| forwards-incoming-eth | `0x7e6cf01e1879e4f7cd451269c4bb2f00afe0ace3` | Simple7702Account | 1 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x8dd5e6816ecbb59535f8c28f611cb3f8fb20216c. |
| unverified-source | `0x2a134fcfc281b9abc2a7442e25d7e6886c127d08` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x02102444bd6065f32485abae024ebb93ee907e0c` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd748e9da436129835db133df9cf38afac2c1a120` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x00000000d185507b193fb99bd8af09b96404d987` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x8fdaf9271c3320cf4941eeb8a312a8cb2bc71fb4` |  | 1 | 1 | 1 | 0% |  |
| no-code | `0x3f17f1962b36e491b30a40b2405849e597ba5fb5` |  | 1 | 0 | 1 | 100% | Delegating to the zero address clears a delegation (revocation). |
| unverified-source | `0xae7871697e04d0404d25acf84cbc1677b1f992ab` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x4986579bcdd269b3f3c51eb0954114b2694afcf4` | UDABatchExecutor | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xb544282ddc2906de7f610e54e08e4f568997017f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x532ba46934e877585b293d582ab6a6b62f0cee44` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf9baf65835420a75098f86ad9394d1f985e7a8f7` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xc641b362915fd6bd6354ab812e0bb8c577314e3f` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x447ff2f127d211befd0f35908af179d8d054d14f` |  | 1 | 1 | 1 | 100% |  |
| verified-source | `0xab77f99a308e52adec555e75d1b5e10a1517a4d2` | BatchCallAndSponsor | 1 | 1 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| no-code | `0x2354c3d1e0d882ec4e8c78e0dc3b2a8c8a6eb1b1` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Delegating to the zero address clears a delegation (revocation). |
| unverified-source | `0xebedd3d6aa666cc49c37c5a755050267ded423aa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x65a7335978af5230377d80adc0544edba5385087` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2759269b4e5dd6b7f9a4877ddd0665c9b5f726dc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x055bb7f6eb04c5cbc2f33cc4c613001577e525d0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xaacf82ac9f7153c81be15c49d7901204cff5091a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x537097dde4fa30ea13713174162d7f40fdeec6aa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe9e6d69e73f88f58fb430a550607f8e7cab1cdec` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb2d78546b197246308733c79ce8be153c6f9321c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x76c721ee8e8749cd19ed6c4f0ae0a74e7fdad76c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x150fde3c26bbb228c5a93122f2e1785aa612d7f0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe4c1e5a16b8379e485c302580a4160d607da5eb3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x543b1742740266245af92ce87caf2af4a14ce4f9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4124a6586759c4ed82e3ea40d5e2889a2bb1951b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3ba2e1758332f860909fb6718c72aaa3b83b91aa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x10ec3c1e01f7598d4a2af94be782b6bc676464f5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x389a2827ebb90cb4a8c131b7aa6f878a7167e6a7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6318a46dbb241a4b837a28fa6091db98d9251849` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5e409eb5fcdee93739677c49dd03a55fdf0294a1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xec9d74a72e534d71acf117b7df7d5fb6129ba337` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5f3994182be183392d355a6041bd958308ec0b12` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf20abc244bce603c1e3f485f8d5aff3132c8bb47` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x60cb5809719a992f9c472ce616ce65f3aaedd1f6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc0654ee41b2c950dd5701d0cc312f08ec556d588` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x90fcbfaeb6523c89465f5ca91dbb0806ff66bb4b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x036c1658c298d7f936b9c97adf78afe0b171c53c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf686a91821d413193bcfd9407b30d69c3eb4c04e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2fcf61ab409b77ad189a92d6ea3f16193d198fda` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdf537cb61d2ee9d7f8412421418c4be8ce9d18df` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9b1cda5aae66398fea1947338325d844cebeffe0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xaff6ed00780d8bfaa50817c4643cbae09a4aca0e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1bb9147638bf1d4e79a3a4b6982fe506dacfedae` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x84df3161cf1bd67afaf859536b97117d2bba835d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5ab7d71250fae48868e317bcb3069a2b5fc81b90` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb2b6c0b29ba1c3f968989ead1f210b775514de1c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x660a0152e187449b52d7e5bf86c94758c32dc4ca` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcce8fdf10905d5dd467c12ea390f3ce9f5b5e61e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5b7efa37337b255af26da6180bb2a4a010565d38` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe0a84127055d076531f5fa6226a95d4c544de7a5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe4b670ee5d0e433558a1da05333c553b935d64e2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3470224764522fff0c94755837cd5ac732ec502e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc32834533edc3f39c18bfec05c4de8cee8bda8d8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xef84ed652631458b437af78291e1e86784a44352` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x07049606b6312be39ea7707bb41d0b45e4cec781` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0caceabf32143f8e3bdcaf86b69f93491beb9da7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x234eb4a89332a8b8a93912c004d47c86348c737d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf93fb77b2eee10f14b209af19f6fd298225d0c20` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7eecc096600588b0bee40a4774432810f2af6d95` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1112cb4d23a9105587d587ba029531f7eb112b9e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd997aa9bf208c58cdc2cfc4acac347b7a11130e2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9d3b7199ee27f93476b9e041c5a1889d8383f1b7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x68c9ebc5b36fbd27c0eb1239176fbe4b49eb6307` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5e91dead5f096cdc6861df500a036de3f1f43caa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x76b1d94189cfdfcd0929be5a85562d3e6e51fd40` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf3384a00bd113c9687d8bdb492ae8eda1829f648` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc711e7902a4016824c3e6e551acb9d8f4dacf0ac` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x47b613acd9bffd820893c99ebcce6b49f162689d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0f635f679741c32864153e97270d74f1e82c1bd6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc805815c6878c41ed56129f69878c970390c5896` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7c4b5596e8fc314824fb393ab21e05b5247e6992` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc0883b40c134a5477175197ae98c9877731f5fac` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2a6ad9dbf47eabc7adc7aefbed00344fcf321540` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfc9697cdda0fb599975c074d4b202f571d8146d1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xaf9139ac44dd55ca17d71c12e5d873ec99dbd1de` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd2d092deb53e0cdb246e6ec65e1800e5adf6f17e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x66c57e097b019b557c1d9097d14c7076f45c1291` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1c103f8709dd778d749259c2cfd32f1736a46447` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x739a36c07c5425a5ed549e111de32d6cf680170c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbb82f547c4b1ac155d3e48b19e4cf7bef0abca17` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6cc5873f7b68eeb0c386da772f94aacecda63b53` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf5d78e4405e47afbcc4663d26d6bc9235cad94e5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3a0dd76ef7b7fc9bda020c6c7f471fd64cf27e5c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x85a1e3cbb71c4d0c068f1c43dd1f3a0c0da6e430` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xaef013bee7c385b0856a2f707e48658888d096b7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x13821b4502ed3d84d10cb99f41857827d7ae5519` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x31d875e7f35163ffcaaa19bc393834bdd77fff54` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1869323dfeb42371e2c7b8e8ac7b0b8c05e047de` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x943a10226b2ab07674adc217db2ca40059cee8b2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x46112768c28e6e7661f080d4b05fbb64c97e41d2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcbcb287df890f81eb341d678566951462ac3c922` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x26c34a382557d91eff1aae3dd8594f48b35c31b4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdb1d1cc113d4780b46634fb32d6b5ad067ae0134` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc2cc49c2ab0741d47ac4edc5d54eb20fbea7efce` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x68239a4f1112a0e192f79fad95ba8cb3de60833f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8e9e96e0939f93c26edcb5b69c5d0ada5f95439c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x79bccedb50c30598db164b2f89566a22004a8230` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcdef3d9da9a66bd592f59cd0dfbbef465ad18fc3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc0facbccb2b18d01ce0b661bd20bb6fb26d2076f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdb035a7653c77ef6dd52f66f6643694ec8497655` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd663c3849a1a8ff451e794413b0131e5997e52bd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd1945bda1c461f68e0157e14c4f97ee3a6444f22` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x0ad09a989f2128ddd2863fda7165af4f5cd33d2f` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xc72f719aeff98e33d4cff993ce9b6f181bfcf58f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0a3648eba6f7abb8ba325b9528513e7e5c73ace7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x25691c5a3dae1b418e5503309b397c6de1d262c2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0b027046198f0d6b2ab196f72b71aae4e6266e13` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe352419fa8b110323a6b48b603d242d736aaa312` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x564609a7ee0873bfb3686dd8b6b68f00ab61dffa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x807545a8f41e54129d64452565b31742ab608b54` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbffa2ee8e34b3e9374b8e0803a5ec67b78807391` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x75d258adf82e985fca0697cafb92cd9075528fe5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6f4aa5d4d267eaaa1f02beca15c393f495f0743f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x55d6503785f1c57e7204ab212ec75897fd036b26` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x529e2042de02705d183835e9fe425fd178a38cd7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf667a1444fdfba77eeb20a34a21d428dc2abbd23` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xddbb9282a536d8418776db7c086b7861ca6b71c9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x40d5ad5ef1b2a177c4bbf4f3a9e3493f61c4261c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x68e97fe3f1dfa3588191ac5b29b8f0e0b458baf7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc3bb4a835395e3337fb54d84ccd43d4f4c743df7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x00ae21a7d371a93d145140ff5c9c1bac464e6461` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x24e084de23bb70ebb1e9af1a1d86bf4263342208` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb4021a17caa8fd5bde4ac1e916f702aff2417f74` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x04859e80ce7271b9cc82583d439384f3573cb396` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7005a4e4c980af3b0e51d3e56366aaed1ee89547` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7d88e6d792609290b167c9588d19a3fc82419c7a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdad9b3e29fb58a5cc45c382169b46839b2a1a6d6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9d4ff621d9781a6392f652109ec1d773da6378ba` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa2a1aedc09693da5bd11117aa56638793b2f99d4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa5e5bd8e4fed36e573e1ff6f3df46443a2fd2963` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfdb936ef5c0961457ef6ec5cfaf885a52e3b3022` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6dc4d205f6797277b58e7a4e3e353d300a9d667f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x88e524f9906503069a82b99c07d04bbd8b721303` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8bd81a034b2049d9c7856d1ebf34083c9d8d8979` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8545222c4bee43bc40b33afe34386907b182c0b5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe4e80f740d655acbdabc8353b92af06912a62ba8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8ff06a46193876c47094f2df6a8f12327f748f47` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x26a3f08c2c0d9a9409a99a16a8dbbda4a4bca5f9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb285402cbc1ee7916358bcd15a2630e74d584f35` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd7af5adde2c13024e2eefacd4f625f1a83e05379` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7903dc77d3c2451a8c6a1a79afcec9c45169e667` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x202c4ef64357b99afe4fa353e436669cd24ed575` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x99fbac8e88056e9b4bd6eaf1cec55069988857ee` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf3c194f737b9295844b3033865ca468ce9c1acfa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x609c4a0f930b69892ce64c7be5fd31aa048239ca` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9ba21e2f63761e9187ee02ac9764c598b08f882a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xac5768a3821f9dc17052c337b691f19a27b8e816` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7c737bb2f1fa6b97ef97f7f71717cbef559740c2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0b3f37526d0480a1f512b9323d64e8147d7157d7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1bd441aa81eb426f880de4c23220dcea17292164` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x92fa5315a95af2af17d5fd352c6d05630d508183` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcce5f3de4c993159d6ea1166c1278f0e08a39eee` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x010f05b20fcfbd317c5c2c509cda20dbf6fca53c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdedd727baad837d2ebf9625c3f7cc25f3ce607de` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8f393980b73b8c8077676e979622bdd10c87db0b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x42471c4c04285a0571adfbe5cc706801ce53e744` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1e7470134b9718e140e0c0543f6dcb190407b8eb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe8c14babf5a09b87f8563dc38c627a3f3ed6d77d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6802e084ea39a77dddc4c42456f9c710fb6494d0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x15d5901ac0ee8ee6c646a5c38f072a086c9ff1cf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2855c0a9e05c219a0be6a7bddd28853bfae2999c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x48205beb1dbcf5fc1cc0e3b2c502ca42bcfc7a44` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5af23d395cb9e9e15cf4a4c9ea7c5eeb0bb3444f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9e35280d8e7d78f409baf7db2978c6866d851ada` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf66310a6dd804cee83122bbb615b8a27f6a62e2c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x36a2aa87d8c62238ff2890b2e452db23c82d397a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1ed2290aa2f44d94ff95def06d57f292b8bd34f7` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x000000000022d473030f116ddee9f6b43ac78ba3` | Permit2 | 1 | 1 | 1 | 0% | None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x709a519eb51f7153b7560a4aa7033ee4ff45a907` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xfab469cb2b50386b29c464315f6eabd4d978163e` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x0b6bc6031d01685fb48779b4c2e81585f5c98524` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0xe5c076c09ecc45cab0cc321d01ef81cb4610cab1` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x7190aa3a9c0fd2c847b14dfa3f9109288fa76990. |
| unverified-source | `0x0000fe19cc85d172085b60836ec91a6d035ddead` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xc28520a80bdac55ed4a6b9e49e3dd94679c08eb8` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x4cd296820a79be0b0aa04ca13db645cd36e627fa` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf91cfc451f1db0d7011fb9305edbb56686053f5f` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x3c082ada03d40e3f8f81869f6189894f28d64dc6` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xc9dc9a3ce543a67b0990367dc8d9bb1d61991890. |
| unverified-source | `0xf6597aefa5faccb6747aebcb4669a27f845c2ecb` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x3cf32d4d57e91e0a1c3658884040889dafbe5103` | RewardyDualEntryAccountV3 | 1 | 1 | 1 | 0% |  |
