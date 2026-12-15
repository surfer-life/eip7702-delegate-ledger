# Latest window

Blocks 26625668–26632867 (2026-12-14T02:56:47Z to 2026-12-15T03:00:11Z): 26699 type-4 transactions, 53453 authorizations, 317 targets.

Share of authorizations by grade: **unverified-source** 37.2%, **known-malicious** 24.6%, **verified-source** 23.5%, **forwards-incoming-eth** 10.9%, **flagged-by-research** 3.2%, **no-code** 0.5%, **verified-but-upgradeable** 0.0%

Signed by 33966 distinct accounts. 458 of them signed for more than one target in the window and produced 7925 of the authorizations. Share of account–target pairs by grade: **unverified-source** 45.6%, **verified-source** 33.7%, **known-malicious** 17.2%, **forwards-incoming-eth** 2.9%, **no-code** 0.5%, **flagged-by-research** 0.0%, **verified-but-upgradeable** 0.0%

| grade | delegate | name | authorizations | accounts | senders | nonce 0 | notes |
|---|---|---|---:|---:|---:|---:|---|
| known-malicious | `0xe6b97aa1490c93c28a14d86c13c9dc9c950643ed` | Poisoner | 10339 | 3147 | 1 | 32% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. |
| unverified-source | `0x6d362d2f7f7e8ed494b0eeeb473abb3728d12c17` |  | 7812 | 7805 | 1 | 99% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x0bcbff74764ca86325f0a3acfc3ded47f2e7f9be` |  | 5381 | 3521 | 1 | 63% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| known-malicious | `0xc43b6c6a43e5760a756a67756b2155c7fa735310` |  | 2837 | 2837 | 1 | 100% | Flagged as scam by Blockscout. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x8a67b5020ee254ef48e3b6a04927f39baf7e408a` |  | 2243 | 23 | 5 | 0% | 23 of the 23 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xcc04506d439d338bde8ebbb074f17a54b7673b95. |
| unverified-source | `0x55fb97cd4d083d1e990fc073b9ca1eb125f34b68` |  | 2106 | 1388 | 1 | 47% |  |
| verified-source | `0xd2e28229f6f2c235e57de2ebc727025a1d0530fb` | Biz | 1942 | 1931 | 17 | 78% | 3 of the 1931 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| flagged-by-research | `0x84d05511614272694d3a9cebe896514dbde51f40` | CrimeEnjoyor | 1701 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x333333320bb4a0345a7a102c49c72b37647aa088, 0x9599ad9a022919435fd718da52b2911043101c41. In 2 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x0000fb7702036ff9f76044a501ac1aa74cbab16b` | UniversalGaslessDelegate | 1455 | 1432 | 67 | 87% |  |
| verified-source | `0x67b743f3642f7cc863c823c6708708d039f65be2` | PackedPayoutWallet | 1439 | 1439 | 1 | 99% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x000000009b1d0af20d8c6d0a44e162d11f9b8f00` | CaliburEntry | 1106 | 1073 | 27 | 92% | 3 of the 1073 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` | EIP7702StatelessDeleGator | 980 | 842 | 414 | 17% | 19 of the 842 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xb94b392b61c16ddb7118849d4970570c07f75dd1` | Tangem7702GaslessExecutorL1 | 969 | 560 | 1 | 12% |  |
| unverified-source | `0x34fff33dc9c0ead473a1878923b3858d8ed04dfb` |  | 943 | 650 | 1 | 12% |  |
| forwards-incoming-eth | `0x2e623468c560072e91d7a94a1dcb2eefbdbe69cb` |  | 900 | 38 | 1 | 0% | 36 of the 38 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x8cd8005bf70f09153b50198d4d3546f8b451bd18. |
| forwards-incoming-eth | `0x8332a5c2f00ab7e20c53210be2192aea7bdc77f0` |  | 813 | 119 | 2 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 106 of the 119 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63a3aaba7b12573ff0a68a45b56eeea5508c4dbf. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| forwards-incoming-eth | `0x293b175e89458db63c0e47d650ea4640b16d3792` |  | 730 | 23 | 1 | 8% | 1 of the 23 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4687239ed32da83ee49bd783094c80cea0a320d4. |
| verified-source | `0xe6cae83bde06e4c305530e199d7217f42808555b` | Simple7702Account | 656 | 628 | 36 | 92% | 6 of the 628 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x69007702764179f14f51cdce752f4f775d74e139` | SemiModularAccount7702 | 628 | 621 | 19 | 56% | 10 of the 621 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xf12286e6f4f9970146ce5239f143b2c335e417a0` |  | 622 | 84 | 1 | 0% | 46 of the 84 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` |  | 539 | 533 | 99 | 69% | 9 of the 533 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x69e6bd1c4082403fc7917a61f6216552fc1a541d` | WalletCore | 516 | 506 | 15 | 85% | 1 of the 506 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x7702cb554e6bfb442cb743a7df23154544a7176c` | EIP7702Proxy | 513 | 511 | 210 | 34% | 3 of the 511 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Marked as malicious on base, optimism (not Ethereum) in the Huang et al. (USENIX Security 2026) artifact. I have not checked whether the code at this address is the same there; treat this as a disagreement to look into, not a verdict. |
| unverified-source | `0x7bafbc8c81159fddf5e1b825d7ba88de0007e40a` |  | 437 | 178 | 1 | 42% |  |
| verified-source | `0x77021100bd87b7008e5e1989d0eb38555d0d0000` | SemiModularAccount7702 | 310 | 307 | 16 | 66% | 12 of the 307 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xcda3577ca7ef65f6b7201e9bd80375f5628d15f7` | Collector | 267 | 267 | 1 | 96% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| no-code | `0x0000000000000000000000000000000000000000` |  | 260 | 171 | 117 | 1% | 96 of the 171 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Delegating to the zero address clears a delegation (revocation). |
| unverified-source | `0xff26b51fb5a6420453f362e26dc5e3d5adbfa208` |  | 252 | 252 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x2e13de8763a53a6af340930fadcad966ee79c845` |  | 252 | 102 | 70 | 1% | 39 of the 102 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63e2f0bf6966256dad9c590de0fb68acc81c1f51. |
| verified-source | `0xd6cedde84be40893d153be9d467cd6ad37875b28` | Kernel | 200 | 198 | 22 | 95% |  |
| verified-source | `0x1f74b4339990db761bc0168f20d294a3a141497e` | RelayAdapt7702 | 196 | 102 | 38 | 51% |  |
| unverified-source | `0x893b612461326a6deeac2dad5ff5cf03e114772f` |  | 192 | 191 | 1 | 4% | 32 of the 191 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x03a8a3ae0b496f6988f467798beb60bd3c81f4ac` |  | 189 | 134 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 132 of the 134 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x8863786bebe8eb9659df00b49f8f1eeec7e2c8c1. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| verified-source | `0x6c35fbcf24e57e5aa2e3aa2ca82e052499d02cf8` | TokenPocketStatelessDelegator | 174 | 174 | 67 | 56% | 3 of the 174 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x000000005c84f8fd50b21cac312528a64437030e` | CaliburEntry | 173 | 173 | 60 | 62% | 1 of the 173 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x5ac4c3f3d60d9186baf971aa1bda7c3924adec4c` | Utila7702Delegate | 143 | 142 | 31 | 85% |  |
| forwards-incoming-eth | `0x8773a2868e4e113381ec94c463d51479fb9a533f` |  | 141 | 137 | 1 | 0% | 40 of the 137 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xf87f1a3d738b5d2b7fe7045870316f9fc2ee1488. |
| verified-source | `0x24b576bc271823bf9c24be627b4363b9b00191e9` | HermesDelegateV1 | 132 | 129 | 10 | 89% | 1 of the 129 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x5328cb0accfb156354710d3d04452963a17af63e` |  | 131 | 131 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x0f9fd457c12999245c2be5645ab61e10f787c72a` |  | 123 | 123 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x43af75a6d6630a3808f51f6bcb2bbf52f579d3c2` |  | 120 | 26 | 1 | 0% | 26 of the 26 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x04ed22293ccc8763c6cbc6d005c4456c538338dd` |  | 120 | 120 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0xaaac4bd7d8bdc080beda8546658867cd45642629` |  | 106 | 106 | 1 | 1% | 28 of the 106 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xf87f1a3d738b5d2b7fe7045870316f9fc2ee1488. |
| forwards-incoming-eth | `0xdc78583d3bb386b055174a485aacfed52ce3d37a` |  | 105 | 90 | 2 | 6% | 41 of the 90 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x11d92f0bdbbe98094595991bf5d3214252fdb662. |
| forwards-incoming-eth | `0x7e6cf01e1879e4f7cd451269c4bb2f00afe0ace3` | Simple7702Account | 101 | 39 | 15 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 37 of the 39 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x8dd5e6816ecbb59535f8c28f611cb3f8fb20216c. |
| unverified-source | `0xb2fd54e47915077f3033dfeb2a95a6babf0fcadd` |  | 100 | 100 | 1 | 0% |  |
| unverified-source | `0x7625a294313de5ef6598cbea9694f59ebfd105c4` |  | 94 | 30 | 1 | 1% | 24 of the 30 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x60b82581a0f2ddbf0f2f3709365f9b9081b16eed` |  | 91 | 76 | 1 | 0% | 76 of the 76 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x269ba5e2d3c430c50178134652b3a948c8b9c307. |
| forwards-incoming-eth | `0xf48fb1a149d7aebba298b9217587e63732a95b8c` |  | 90 | 78 | 1 | 0% | 77 of the 78 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa1e9d613ccecf9d97a1961a5e8a59b3b07a16d0e. |
| verified-source | `0x7785a22facd31db653ba4928f1d5b81d093f0b2f` | BasicSmartAccount | 88 | 34 | 4 | 15% |  |
| verified-source | `0xa34e1e389097409aa65ff374af50b402e4a8f5c3` | DfnsSmartAccount | 82 | 81 | 10 | 99% |  |
| unverified-source | `0x027f5eed8c0f8b9d8e68f60dc437175af7b52ff9` |  | 76 | 76 | 2 | 87% |  |
| verified-source | `0x68556d641d419817b3a8ddc9418a84352c93fb95` | EIP7702Contract | 68 | 62 | 2 | 6% | 46 of the 62 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x79cd70284ed78fc78e459bdff06a06177f7375d9` | BatchCallAndSponsor | 62 | 62 | 4 | 95% |  |
| unverified-source | `0x0a24b848b27117581c1cb2c3002cd317e47694dd` |  | 61 | 43 | 1 | 0% | 24 of the 43 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x84949ad6b63e7f4c0c87cc870a70a735e6be93ae` |  | 61 | 61 | 1 | 7% | 54 of the 61 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x955d84139e7621bc571b117d8eb5d28a4a222c6f` | TKGasDelegate | 58 | 58 | 35 | 97% |  |
| verified-source | `0x05ae73c5925d843864ae6f261f3175de2ebcd963` | RelayAdapt7702 | 55 | 55 | 6 | 95% |  |
| unverified-source | `0x000d4c8bd3fcf1d03535d14aa41e7ef560709627` |  | 53 | 53 | 3 | 4% | 14 of the 53 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xb55387309203aeabb56339da3c4c0fa3e7a04a96` | TransferContract | 46 | 46 | 2 | 87% |  |
| unverified-source | `0x1c6db07a3e01421f74f38e13172fed6ddd985c71` |  | 41 | 41 | 1 | 98% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x612373d7003d694220f7800eeaf8e3924c0951d3` | CaliburEntry | 40 | 39 | 39 | 0% | 2 of the 39 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x535023ed14a1862444ec29d0fe07cf3092c73bc2` |  | 39 | 12 | 12 | 0% |  |
| verified-source | `0x8544e1d67ac134ce6642cd086cca98df3f0a4c3f` | Consent7702Account | 38 | 38 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0xca11bde05977b3631167028862be2a173976ca11` | Multicall3 | 36 | 36 | 1 | 6% | 2 of the 36 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x74abd7dc7017f6ee00302f3cd2653096befd86bf` |  | 34 | 34 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| flagged-by-research | `0xb6da1852c218d74257593126fdfbd20f0bceb2a8` | Porwarder | 32 | 3 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x9599ad9a022919435fd718da52b2911043101c41, 0x986baca66bffe4456b84256a33696ef4c66eb6d4. In 2 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x54bf93ee1a08af3c90c1cf9973d6e95be9ef65d7` |  | 28 | 3 | 2 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xf9b681edbe2260b5e508c78ad56878432cd548fc` | TransferDelegate | 23 | 23 | 3 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0xe73d866b2acc6f93476a722ad2d26c89104d360b` | SimpleCustodySponsorV2 | 23 | 19 | 1 | 43% |  |
| unverified-source | `0xbff64ed6f97e06fc1220105cedef7eccb0c5036a` |  | 22 | 22 | 1 | 5% | 2 of the 22 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xb544282ddc2906de7f610e54e08e4f568997017f` |  | 22 | 20 | 1 | 5% | 14 of the 20 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xad9cca330a131cd3bf3886db21d734ec60ab3076` | BatchCallAndSponsor | 21 | 21 | 1 | 95% |  |
| unverified-source | `0x53347df5d2e3f3df9426a98a3054a5d5075d5144` |  | 19 | 15 | 1 | 0% | 7 of the 15 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x4eff4d390d89b2195fe3cb63b06731ae584a1375` |  | 19 | 19 | 5 | 100% |  |
| unverified-source | `0x2fe8985f710efe2bf5f1c6e9035ef9f21eb0a6d4` |  | 17 | 6 | 1 | 0% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xe40ccb2d94975c51bff0c004efdfd9b3a5796fa4` | SmartWalletEntry | 15 | 13 | 13 | 0% | 12 of the 13 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x27bfd156c8c0df64e6a863c589dc9593ddac3ee2` |  | 15 | 12 | 1 | 0% |  |
| forwards-incoming-eth | `0xcd7b35a913dff15a364e4611d2db1cfcb179ae5b` |  | 15 | 10 | 1 | 20% | 4 of the 10 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x07b26e3e228778b6c132b1cbaa9a716f72bbf05b. |
| unverified-source | `0x834ac06d49d7b7aeb625b2b46c564731254a5a4f` |  | 15 | 3 | 1 | 0% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x3516d8db77e41319011f4265cd61e743e9b9822c` |  | 14 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x5a7fc11397e9a8ad41bf10bf13f22b0a63f96f6d` | AmbireAccount7702 | 14 | 14 | 13 | 64% |  |
| forwards-incoming-eth | `0x1bcc6b722dd35072823ea7f80b50442aaf57aac5` |  | 14 | 14 | 1 | 100% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa7c91c2911206de0d3054372d6af188fb11af07a. |
| unverified-source | `0xc1c1e18accec66ce640633d638102b3efba4d596` |  | 14 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xda98669de7f4c4d5c2e41baf12574a67ecc25619` |  | 14 | 6 | 1 | 7% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xc3564e2095885bd4c5dde9a3691c9bec9387fd3a` |  | 14 | 2 | 1 | 14% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x45e87d68ff89dd2bc7729a86e776af9393ebf845` |  | 12 | 8 | 1 | 0% | 5 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x89fc1e38e17539e681b878eba80ba4500e12db26. |
| forwards-incoming-eth | `0x32ecfd6b17e48b760714a76a4155cca1e82daf1a` |  | 10 | 2 | 1 | 10% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x7190aa3a9c0fd2c847b14dfa3f9109288fa76990. |
| unverified-source | `0x31bd0fb85363cb12ab269d67a5f3e23cb632b5a5` |  | 9 | 9 | 9 | 0% |  |
| unverified-source | `0x0458e7e4d520353304cb149901738c8ed9bf6917` |  | 8 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xcc0c946eecf01a4bc76bc333ea74ceb04756f17b` | TokenPocketSimple7702Account | 8 | 8 | 5 | 50% |  |
| unverified-source | `0xa18f2bcf68d487bc8cb3a112276359dfc49ec247` |  | 8 | 7 | 1 | 38% |  |
| unverified-source | `0x314509b80105dedc4f95d66d24df625ab04c50ec` |  | 8 | 1 | 1 | 12% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x14f01bbaa1dcff8f12bfe1cd54b58a7ebe211b29` | BronAccount | 7 | 7 | 1 | 86% |  |
| verified-source | `0x4986579bcdd269b3f3c51eb0954114b2694afcf4` | UDABatchExecutor | 7 | 7 | 1 | 100% |  |
| verified-source | `0x3e515544f8d8293b0a353e10ff3b7ca03b52f35b` | MinimalAccount | 7 | 7 | 1 | 100% |  |
| verified-source | `0xe2aad4ae4eda149d9eb8bc885529ef2ee04f62d7` | BatchCallAndSponsor | 7 | 7 | 3 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x9c34ac9479ea7b9f5df8525ff5ed98363057a87e` | Crime | 7 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd334f6bcf97ca0ed2d8bd68affb81edafe342674` |  | 7 | 6 | 2 | 0% |  |
| forwards-incoming-eth | `0x72980245b606c242b84e0fd1bdce409c921f1137` |  | 7 | 6 | 1 | 0% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xeefba1c677f063c3b76b2a7d9b9387d114a77dd2. |
| unverified-source | `0xfb1b8fb55d1aabeb96bc1c36a9754b28e46a8b6a` |  | 6 | 6 | 3 | 100% |  |
| verified-source | `0x3427a6911210aac809e6d0bfeea6dea570c9bb58` | GaslessDelegate | 6 | 3 | 1 | 0% |  |
| verified-source | `0x4cd241e8d1510e30b2076397afc7508ae59c66c9` | Simple7702Account | 6 | 6 | 6 | 0% |  |
| verified-source | `0xa2c6eb5f4095a19571a206f39612faadbbe702cf` | UxuySmartProxyV3 | 6 | 6 | 4 | 100% |  |
| unverified-source | `0x399fbfea9fce84e57976c5c57d6ce7725a7f96f4` |  | 6 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xb24043ebdc72ddc1923ec749cfbdfbeff3fc82f6` | HinkalWallet | 6 | 6 | 2 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x205c743eaa91f8b8f676722292052bc7411bcad8` |  | 6 | 6 | 2 | 17% | 2 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x2a088149132c101f8120d157e9f34a172efab61f` |  | 6 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x0fbad409ab8783c43a6d6b40d6fec737f2a4a8cd` |  | 5 | 5 | 1 | 100% |  |
| unverified-source | `0x53e3ba12677c461939ef60c94abe33d8a833da10` |  | 5 | 5 | 1 | 20% |  |
| unverified-source | `0x08bf3aa11cf3063ae49c9383e74eb72b3329aa24` |  | 5 | 3 | 3 | 0% |  |
| unverified-source | `0x0fff2af021d9e5cfaf69df5e32d27bb73f11c2b5` |  | 5 | 5 | 1 | 0% | 4 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x63ba670532d075dbd9687d8dc6dab290ad2966b3` |  | 5 | 5 | 1 | 0% | 5 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 5 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x3cf32d4d57e91e0a1c3658884040889dafbe5103` | RewardyDualEntryAccountV3 | 4 | 4 | 4 | 75% |  |
| unverified-source | `0x042b7c2b18823d494937f5e0279801cd5a8377c0` |  | 4 | 3 | 1 | 75% |  |
| verified-source | `0x2f5e05a65f25d7bec3d8f02a9689cdf43eccd3e6` | MerchantConsolidator | 4 | 4 | 1 | 25% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x7a71c5f7a17fef4a008648f757e45b9b91e54c93` |  | 4 | 4 | 1 | 0% |  |
| unverified-source | `0x343ba89125228f99f3f8afaf8d52e5add227627b` |  | 4 | 1 | 1 | 0% |  |
| unverified-source | `0x59ca93815fd6d8fa358be4de4c43a40522a51eb3` |  | 4 | 2 | 1 | 25% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd183b0645e538147c5604f3bfb42ba09c8f3066b` |  | 4 | 4 | 1 | 0% | 2 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x1b795c5f2e66a56969be5216f45773feca5e6588` |  | 4 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xe25746b0d27518e6f6219d44ab3cb42fb1d5adae` |  | 4 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x61e1115ce1ec5005d4d75aef30f2518572946fd4` |  | 4 | 1 | 1 | 25% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xe891508aa47b76c36bd6824079d87a1a8a54e8ae. |
| unverified-source | `0xbfe2e6570118a226075d00258f581553971419db` |  | 4 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| flagged-by-research | `0x540fe9bec2470e93aa911906eb560ad6647612c2` | CrimeEnjoyor2 | 3 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x0456764aba68faf617ffc5557f74995bf4517a91` |  | 3 | 3 | 3 | 0% |  |
| unverified-source | `0x14eb85c766a24fa18a2008d9d2ba69344830e938` |  | 3 | 3 | 2 | 100% |  |
| unverified-source | `0xd1945bda1c461f68e0157e14c4f97ee3a6444f22` |  | 3 | 3 | 1 | 100% |  |
| verified-but-upgradeable | `0x7c27e3aecbf42879b64d76f604dc3430f4886462` | EIP7702Proxy | 3 | 3 | 3 | 100% |  |
| unverified-source | `0x3993dacd0ca1237820c3cccb9c112a86426c6430` |  | 3 | 3 | 1 | 100% |  |
| forwards-incoming-eth | `0x92e0eff1046ba2c2de30eaa8bfdb18f558e01d20` |  | 3 | 3 | 1 | 0% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x3c286c8abf1c47944492b59370c954c65aa2a690. |
| unverified-source | `0xcc1b2113c8775c545660a8ac0bebe425da12f938` |  | 3 | 3 | 3 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x7db4a82b147ea8ec6513601963a4e3b203b396f7` |  | 3 | 3 | 3 | 0% |  |
| unverified-source | `0xfe593c393bae5aa57c81a15c20810df99c40d70d` |  | 3 | 3 | 1 | 0% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x6d42377d3559a1555ba8d680132041e43a731fce` |  | 3 | 3 | 1 | 0% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xe010afba363bc659aa2fb6d2c1a8dd20b8931193` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xa7b52d3de3db225f1c180e184aa5c8fc79e17b62` |  | 3 | 3 | 1 | 0% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xba6ae6055d77b997bd68578040829f61d49792ff` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x613fb8bfed8711310a61a14f82f7fdbfb1e37c9e` | AlignedAccountProxy | 3 | 3 | 1 | 100% | Verified on Sourcify; Blockscout did not report it as verified in this run. |
| verified-source | `0xb2fe786ec2584bac0217251cabc485e0b1116a9e` | AmbireAccount7702 | 2 | 2 | 2 | 100% |  |
| unverified-source | `0x3c082ada03d40e3f8f81869f6189894f28d64dc6` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x51fa1cce1c8b11dd89a053544d02c71c275cdec8` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x603baf3cfc93fb35e19352b9d059785cab078cfb` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x86485b8eed03bd710bf243982392dc61f3257785` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x487db2fd20522c4a3ed542249483d9a12de66b1f` | Simple7702Account | 2 | 1 | 1 | 0% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x9ca17ae960e31cb4441e01acc49c91c04f42b0cc` |  | 2 | 2 | 1 | 0% |  |
| unverified-source | `0x4f577087064ea4b5cf294d44cfd56275d9d1ed18` |  | 2 | 2 | 1 | 50% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x34bda329c6718d03ad3c423a03b20a23e4c4d95b` |  | 2 | 2 | 2 | 0% |  |
| unverified-source | `0x00000000228a69a77a83bba0d354505b8d17dc65` |  | 2 | 2 | 2 | 100% |  |
| verified-source | `0xab77f99a308e52adec555e75d1b5e10a1517a4d2` | BatchCallAndSponsor | 2 | 2 | 1 | 50% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xfe8abbd9847af7b02ff9a43eab797917f2140e3f` |  | 2 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x393d1bf0c7866c5a7a6dcf36998f2413cf907d53` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x8ec40fbf614141e8f914f95a4580aa9e61706fda` | StealthIntentAccountV2 | 2 | 1 | 1 | 0% |  |
| verified-source | `0x74b02e949024b3cc3473215a6175de48b90c92f4` | UniversalExecutor | 2 | 2 | 1 | 50% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x260b14eed940039ba19ee654b873d07588f29e92` |  | 2 | 2 | 1 | 50% |  |
| unverified-source | `0x24a9778792938259286bdc1c79d797cfe6d4957a` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xb099bbbc3b6c1214ebc1937c0bc9f1b862e770b1` |  | 2 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x77c4148eb259301b98edd9f14cc01a61e90c28bf` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x3ae1f70cf6da80955936f5599d103fcf62162d10` | Reconstructed | 2 | 2 | 1 | 50% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x43b18f8fb488e30d524757d78da1438881d1aaaa. |
| unverified-source | `0x07241d6ae14a6605e12a5febc187885d91b40da0` |  | 2 | 2 | 2 | 0% |  |
| unverified-source | `0x149504f352d86b73bb50b9ea0ee8992ee1f7a735` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xf7f2d6b66e94cfc9146dd03d7834d43ee15ce8d2` |  | 2 | 1 | 1 | 0% |  |
| unverified-source | `0x80d95b9131883cbf4ec56ab7f2d96e23ae9a8b5c` |  | 2 | 2 | 1 | 100% |  |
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
| unverified-source | `0x47e747f5e8cb5819c966292dd969d989ae9dea5e` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x8e8cad652d76e2396d2f8a0b1cd8ea3261b331f6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xba50a580161cb30933fbbb661adfcdcb239c07db` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd0db2c7fe635207d513e0f11ff7cce337781f1ce` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xeee31de70d0eed36e098d5145098b89723a3cc93` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x47410d121512bc265eb8991ef3a65203f6d56c7e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x026666135f7dc293f180fa8ac5784df11c21018d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3f8c739266b0bbbf66e917000dd095ed766948e3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbf51d0fd4152f6b57cdffeb6c34a7a4704ad14b4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x62a1efbcb0af915306e7799e3c2b7808deb154a9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4b2296328ed695437e42800421a8117f6e0e58cf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa9d7bccc9ecac9107be2d792ac26f4572e7f69fe` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbc64749d8073b0229bbdfeeb814551f2be9b13c3` |  | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x0f292e6c0998fe636fa0694545734319b078c815` |  | 1 | 1 | 1 | 100% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x76a27ccbb1b353f92967304346caa229e4e1c9d4. |
| unverified-source | `0xe9a94d06658f88c1bd02e812bccbf8c518f5a885` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfd683e9a823d72519df87f69f0beb2113cb6a3a5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x223230001e9e6c9923c3ad7c1221090e66a627af` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5b7c558807f588bfc2c98b963c47751ec8afbcac` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9e8f64293f1bf25226793be792ea48eb03092d40` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc91d8c3d96aaeb72f595b2cca9396b7c3430afe2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xffe20f5d866c7a2347778776a7ea177dd7671e19` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdf441a9de67979d795ba47e83b7c3a46e4945dc3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xceaba63d73397b63f5b847ee7447c384d7577ca4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3bb5da905b3e493d58ac9d1fac91728913d900ad` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd06c5e3fb9e22f0780494c70be8676cec83a70b0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa90daf3ec1e9475c5996eee3f6b0bd8d66b48110` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4723bfb978e45e5c06c45f16ab2d2649edb00fc5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x653b899bf4bf5a0edf996e9f4b6b3b870b4a2e2f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdabd157bc8639e29e616bd65d23bcbfab89a69a9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5d974295b5db080f212a2535b3e14caf6c5d4a61` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x479c220259d556d250203f723d3c7b8944628330` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xca1252293d2db5cfd0f0e3753697e8bbdb55c604` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x39e2f2f948a5efc236709df430b5fd133f87e890` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5a05e136f6e9c7da9569339fb3a6f268bd6dd256` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x65186a0fa3c60190ffdacb9b9cabc16377e79aed` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdd3fc6e15db5d798fd3e593232d7e003e594ae91` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x790cdd50023edc376da083e7ccd626e2b6f7a970` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbae319053918f4c1d85a57089efd04fc5d162f9e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x85bbf1cf05a1587d01f29e0d097b5b9def74a32e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8d61b74303dc61ee39bdaaac932935151c0f0e88` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x50fb0a3e2bb951c8bf21a4d3eafa4d502b601e36` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2f42cf7a671606b6f8b77c8472f461f37f23c1a0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb1eec84b57aba2924f95e82d971cb91742311fc5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8b67161d5cd15800750c1be5e298757ee419ac0e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5d02f2a39ff661021125efa538dd9e525f7a206a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2d325f2dc03c1ac9b189f43f70fc0072d489e169` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x80e09f9795c03227381564809c32a27d596caef0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1560cdddfae844c1dd1fea7b9c436e2b78fc0af2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3fa7df1e536e04ed92eebf01f8f8ac2b54c91f24` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x32e3c50a00d06a710740dabf59d5f1d9eef0ae7c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0e58964513e6043b8966848cfc320ac7717e6073` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x18c24708dc59c2abed84fcd2fc5c80845ce4347c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4e3ffd7584cc0fac1fe54c89b6b911c7a4a66fbd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd770a20f678ee60ca7e43a2681900a00881c5c7d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x069bc8d42997f19cdccad38d8e4941a6f0940233` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfe47c1bcf85fa9adadbc75be780a729bb44d26af` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x10e2df0bff529f8416e90eeac12664bc093e88f8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8c5cb0126d6af215d70af91b3c1405acbdbaabbf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x60b6faa71eaf50070de56f9e55e1b23fa9f47d2b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x94788a1c589000a4e7ddd6913199e67c6733dfed` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x686634f98963560025a5c51473d5252bf43e604d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x61cbcb396b46bd94c296ba9aec720dfd172caf7d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x885cdb7d5579cd7e25a68b485c9c316a52ed509e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8403bccec365674a6063fd9a64620fa5d39763d4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x907bb32bcd1e7ef30495651271a801b4b4cc0e28` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb019f73e82ba99e6bd47ca4f10e942711147de8d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6a1853f2813f9c6c2d0b4d7c40645e81d70389d8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x14b0dfc85e0d16450bf381cbb42dc1f9768d5c52` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8f898aaf04dc29a68f84ea740e0d7b64517fbbd1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa6c8e7eeb7723b83fed507d08b9a76b96fa57f85` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xef40acdb728e0feabafb07ab89bd0cdc9d3d7fab` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xee11b989cf7784209c78056c6f5191ac8e07b9f4` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xdc86dea6ee5a9d4df5b6f4ea8f469be4c1aebc3d` |  | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x0b429d3b676234299cd06d6365539b59c8627ad1` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x8cd8005bf70f09153b50198d4d3546f8b451bd18. |
| unverified-source | `0x8da00456ffc3a0ba1a69d359ad1447b88a4285b0` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xabc7702001069fd36a9823afa34b8cf8b943c3f0` |  | 1 | 1 | 1 | 100% |  |
| verified-source | `0xbd13a1209377cd332dd53a1f141b1d157e1b4f78` | BatchExecutor7702 | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xadcb814812ca5d40d44d70917fb4cf945bf45b9f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd00e628a486a7d48471e918623332de5b98e0103` |  | 1 | 1 | 1 | 100% |  |
| verified-source | `0x0000000020fe2f30453074ad916edeb653ec7e9d` | Nexus | 1 | 1 | 1 | 100% |  |
| verified-source | `0xace5081c47510c85c4f78c6ec42f2b2351a3c7f2` | SupportETH | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xa93f476e66f7b456fcca575cdb261d887c7ab463` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x84c8c7111d2086ea4f4ebe0714f366969cf2a58b` |  | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xd7d20e03c9793bd1b63291eea0021c8cc096a915` | EIP7702Delegate | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x61f1bdc0028934a45c4d8864637248da6e0aed96` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7ba303638ed907ba4e52a01818b496a0b16fa58b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd3d0c1fc49d6ec652b83706bd702f14fdf74a58b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x3d965cfdda791589ccab955498d509f2f7e30b79` | Atlas | 1 | 1 | 1 | 100% |  |
| verified-source | `0x6d154b2eccaf6c9d2ae0d07897d4cf522ecb2e93` | ExecutorV2 | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x9f3c725b26b7bf300ca5b5f68dffb3939d53d101` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x94251685556fb3846ffd1df5a5e505a9d85de58b` |  | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x2d67f1ad2375249ce7f87dae2c0f105ac3e30b89` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xf3a4e99b1f04d70aa3d65031a87f49f8fb47b70d. |
| unverified-source | `0xa854b622bd75fdb8b50b575a4b8c746ca3c1658b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x4cf313292eedeffa6dd2157db74f56cf531c258b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xe9b17d670f9575caac555d1e1975d9bb1bace58b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x532ba46934e877585b293d582ab6a6b62f0cee44` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x49202decb3be7b3cc14d9f83cc7bf270f33e8277` | PayfromDelegate | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xfffa86dcf75129ff0a7a9d4147faeac9be71269c` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x2167587e292e950a3550a9713eff6deaef03658b` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x000000004f43c49e93c970e84001853a70923b03` | Nexus | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xd086d522c3e4e5b5545aa4c420ab1670718bdfa6` |  | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x2c3cbe3b2cf2015602045e9b4b0f180897b369c1` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x3ad99ec3d04af6e2001d2c070d986ba4b9b8f745. |
| verified-source | `0x079596b325d8d3b776ab304eb4b3ffe993a3abe9` | Contract | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x649a7103d0df2cadb9082700040c8e4119015841` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xa5ebeba5aacd1667296073a68a1bba97f23a8428` |  | 1 | 1 | 1 | 100% |  |
| verified-source | `0x9c24f8c2980f3e99836b9e59cab0cdfe103db8e6` | SmartWalletDelegate | 1 | 1 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x43349f9b1b9e4f8cf096b2c1ccb7fd70c829b567` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xbdec1ad2fc0f326b219bb3d45416a20214b12112` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x9eb6a71464d4c19a0b096a57bf4a01ec1c915c38` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x7bc26ea81744e60c51d85369762b425b54bbd28d` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x2b0f06f7717bb606d0c7cdf0df3960c980be0c52` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbddeff0b96fe9645a2fff4f832d25fc3cfe4e338` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd4a188c3b4e56b6a2cdb49f06190c883c137f4d6` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x467811e9b4b08e3bc99fcd919afa9c622798683a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x02102444bd6065f32485abae024ebb93ee907e0c` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x00000000bebedb7c30ee418158e26e31a5a8f3e2` | BasicEOABatchExecutor | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1281ac955f3b63d516d2a6ba4a8cde964635684b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x8b768a897c8b0097f6bff5729d73c0ab123eaa57` | Rescuefi | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb197b363d5329b31fd0aeeac74c7b12602b71a69` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x6bed87dce697ea4d73d98c10af8723dbb44bfdf5` |  | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x911a30ce46db7a5ce5f268658895572d1b0c8e1b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x69d016bcdc926b3719d6e1c239e0d3a5fca43c20` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x6c48d8ae9107d3c91b71e09f57282505d19c4123. |
| unverified-source | `0x75b1d7cda703e482d3116131546d5d39227c1eef` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x183cb0f9b078827fc94820ff55b103dd6f75ac53` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x42d080c0312dee4007afedb6e04b34fdfc8f2e1f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd208fcea4077cb1bfc7d4e7d3d45ae28de430c6b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xba59836b94c47f5bf5020350d873847d16dce3b6` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x252fe07aff7bf7f39704a615b1b347827e90db7f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdc038ad359c054f9a0303acfe365d1b26db3237d` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x575456fa1004eb5c6331cdbbf9f0e5acce5d87be` |  | 1 | 1 | 1 | 100% |  |
