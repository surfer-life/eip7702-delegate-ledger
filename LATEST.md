# Latest window

Blocks 26539841–26547040 (2026-12-02T03:48:11Z to 2026-12-03T03:52:11Z): 29085 type-4 transactions, 50507 authorizations, 324 targets.

Share of authorizations by grade: **unverified-source** 27.6%, **known-malicious** 25.8%, **verified-source** 24.5%, **forwards-incoming-eth** 17.1%, **flagged-by-research** 4.1%, **no-code** 0.9%, **verified-but-upgradeable** 0.0%, **evidence-missing** 0.0%

Signed by 29152 distinct accounts. 1162 of them signed for more than one target in the window and produced 13644 of the authorizations. Share of account–target pairs by grade: **verified-source** 37.0%, **unverified-source** 29.2%, **known-malicious** 25.2%, **forwards-incoming-eth** 7.7%, **no-code** 0.9%, **verified-but-upgradeable** 0.0%, **flagged-by-research** 0.0%, **evidence-missing** 0.0%

| grade | delegate | name | authorizations | accounts | senders | nonce 0 | notes |
|---|---|---|---:|---:|---:|---:|---|
| known-malicious | `0xe6b97aa1490c93c28a14d86c13c9dc9c950643ed` | Poisoner | 8178 | 3091 | 1 | 39% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. |
| unverified-source | `0x0bcbff74764ca86325f0a3acfc3ded47f2e7f9be` |  | 4602 | 2268 | 1 | 49% |  |
| forwards-incoming-eth | `0x8a67b5020ee254ef48e3b6a04927f39baf7e408a` |  | 3699 | 39 | 6 | 0% | 39 of the 39 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xcc04506d439d338bde8ebbb074f17a54b7673b95. |
| known-malicious | `0xc43b6c6a43e5760a756a67756b2155c7fa735310` |  | 3474 | 3474 | 1 | 100% | Flagged as scam by Blockscout. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x7bafbc8c81159fddf5e1b825d7ba88de0007e40a` |  | 3432 | 3176 | 1 | 93% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x8332a5c2f00ab7e20c53210be2192aea7bdc77f0` |  | 2604 | 652 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 650 of the 652 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x63a3aaba7b12573ff0a68a45b56eeea5508c4dbf. In 1 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| flagged-by-research | `0x84d05511614272694d3a9cebe896514dbde51f40` | CrimeEnjoyor | 2067 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x333333320bb4a0345a7a102c49c72b37647aa088. In 2 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| verified-source | `0xd2e28229f6f2c235e57de2ebc727025a1d0530fb` | Biz | 1838 | 1831 | 19 | 79% | 2 of the 1831 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x0000fb7702036ff9f76044a501ac1aa74cbab16b` | UniversalGaslessDelegate | 1539 | 1510 | 77 | 88% |  |
| verified-source | `0x67b743f3642f7cc863c823c6708708d039f65be2` | PackedPayoutWallet | 1537 | 1537 | 1 | 98% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| known-malicious | `0xcf132170921ef4c4cd95dc7a5d936263dc3273fe` | Poisoner | 1386 | 1386 | 1 | 100% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x2e623468c560072e91d7a94a1dcb2eefbdbe69cb` |  | 1115 | 54 | 1 | 0% | 54 of the 54 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x34fff33dc9c0ead473a1878923b3858d8ed04dfb` |  | 1063 | 762 | 1 | 9% |  |
| verified-source | `0xb94b392b61c16ddb7118849d4970570c07f75dd1` | Tangem7702GaslessExecutorL1 | 963 | 538 | 1 | 11% |  |
| verified-source | `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` | EIP7702StatelessDeleGator | 904 | 868 | 495 | 14% | 17 of the 868 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Verified on Sourcify; Blockscout did not report it as verified in this run. |
| forwards-incoming-eth | `0x4049d89f5c83a76aff4a1ddffc504da5e0597bff` |  | 888 | 786 | 1 | 0% | 786 of the 786 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa1b1444fdc5a78961b5288b37a517d489e26a4da. |
| verified-source | `0x69007702764179f14f51cdce752f4f775d74e139` | SemiModularAccount7702 | 796 | 791 | 28 | 48% | 5 of the 791 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Verified on Sourcify; Blockscout did not report it as verified in this run. |
| verified-source | `0xe6cae83bde06e4c305530e199d7217f42808555b` | Simple7702Account | 752 | 732 | 32 | 94% | 1 of the 732 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x7625a294313de5ef6598cbea9694f59ebfd105c4` |  | 712 | 367 | 1 | 0% | 340 of the 367 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x7702cb554e6bfb442cb743a7df23154544a7176c` | EIP7702Proxy | 544 | 542 | 236 | 35% | 2 of the 542 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Marked as malicious on base, optimism (not Ethereum) in the Huang et al. (USENIX Security 2026) artifact. I have not checked whether the code at this address is the same there; treat this as a disagreement to look into, not a verdict. |
| unverified-source | `0x490aac77c960b0569c8e446ac7e12490bd44ca1d` |  | 530 | 520 | 87 | 72% | 8 of the 520 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x000000009b1d0af20d8c6d0a44e162d11f9b8f00` | CaliburEntry | 505 | 496 | 28 | 78% | 4 of the 496 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x69e6bd1c4082403fc7917a61f6216552fc1a541d` | WalletCore | 479 | 460 | 15 | 80% | 4 of the 460 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Verified on Sourcify; Blockscout did not report it as verified in this run. |
| forwards-incoming-eth | `0x2e13de8763a53a6af340930fadcad966ee79c845` |  | 477 | 159 | 92 | 0% | 57 of the 159 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63e2f0bf6966256dad9c590de0fb68acc81c1f51. |
| no-code | `0x0000000000000000000000000000000000000000` |  | 445 | 287 | 130 | 1% | 200 of the 287 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Delegating to the zero address clears a delegation (revocation). |
| forwards-incoming-eth | `0x03a8a3ae0b496f6988f467798beb60bd3c81f4ac` |  | 441 | 338 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 338 of the 338 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x8863786bebe8eb9659df00b49f8f1eeec7e2c8c1. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| verified-source | `0x77021100bd87b7008e5e1989d0eb38555d0d0000` | SemiModularAccount7702 | 335 | 335 | 22 | 67% | 14 of the 335 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Verified on Sourcify; Blockscout did not report it as verified in this run. |
| verified-source | `0xcda3577ca7ef65f6b7201e9bd80375f5628d15f7` | Collector | 301 | 301 | 1 | 96% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0xdc78583d3bb386b055174a485aacfed52ce3d37a` |  | 283 | 255 | 1 | 2% | 151 of the 255 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x11d92f0bdbbe98094595991bf5d3214252fdb662. |
| unverified-source | `0x893b612461326a6deeac2dad5ff5cf03e114772f` |  | 260 | 258 | 1 | 2% | 87 of the 258 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xd6cedde84be40893d153be9d467cd6ad37875b28` | Kernel | 244 | 243 | 26 | 99% | Verified on Sourcify; Blockscout did not report it as verified in this run. |
| unverified-source | `0x86485b8eed03bd710bf243982392dc61f3257785` |  | 240 | 80 | 1 | 0% | 80 of the 80 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xff26b51fb5a6420453f362e26dc5e3d5adbfa208` |  | 229 | 229 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0xbf8cbeb12be50974d95e06f9c70073d99db0f57e` |  | 208 | 201 | 1 | 6% | 199 of the 201 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x1f74b4339990db761bc0168f20d294a3a141497e` | RelayAdapt7702 | 206 | 116 | 49 | 55% |  |
| unverified-source | `0x0f9fd457c12999245c2be5645ab61e10f787c72a` |  | 176 | 176 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x5ac4c3f3d60d9186baf971aa1bda7c3924adec4c` | Utila7702Delegate | 169 | 168 | 29 | 86% |  |
| verified-source | `0x6c35fbcf24e57e5aa2e3aa2ca82e052499d02cf8` | TokenPocketStatelessDelegator | 161 | 161 | 52 | 56% | Verified on Sourcify; Blockscout did not report it as verified in this run. |
| verified-source | `0xa34e1e389097409aa65ff374af50b402e4a8f5c3` | DfnsSmartAccount | 153 | 149 | 14 | 96% |  |
| verified-source | `0x000000005c84f8fd50b21cac312528a64437030e` | CaliburEntry | 151 | 150 | 71 | 48% | 1 of the 150 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x24b576bc271823bf9c24be627b4363b9b00191e9` | HermesDelegateV1 | 148 | 148 | 14 | 89% | 1 of the 148 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x4eff4d390d89b2195fe3cb63b06731ae584a1375` |  | 117 | 117 | 8 | 100% |  |
| verified-source | `0x7785a22facd31db653ba4928f1d5b81d093f0b2f` | BasicSmartAccount | 113 | 61 | 4 | 26% |  |
| unverified-source | `0x8e13000d307c02dfef9c5c2d23f92a90824c918a` |  | 107 | 107 | 1 | 1% | 101 of the 107 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x5328cb0accfb156354710d3d04452963a17af63e` |  | 87 | 87 | 1 | 99% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x4a6246d831fbd9694f44f2826938f2352dce8511` |  | 68 | 68 | 1 | 51% |  |
| forwards-incoming-eth | `0x60b82581a0f2ddbf0f2f3709365f9b9081b16eed` |  | 67 | 52 | 1 | 0% | 52 of the 52 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x269ba5e2d3c430c50178134652b3a948c8b9c307. |
| unverified-source | `0x6da5f3cc16d1a15acb93abfb741f2ad12e038922` |  | 67 | 65 | 1 | 25% | 36 of the 65 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x027f5eed8c0f8b9d8e68f60dc437175af7b52ff9` |  | 61 | 61 | 2 | 93% |  |
| unverified-source | `0x65d1ee9805cee637a0275d8108c5f7405fe1359b` |  | 61 | 61 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x8773a2868e4e113381ec94c463d51479fb9a533f` |  | 57 | 57 | 1 | 0% | 5 of the 57 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xf87f1a3d738b5d2b7fe7045870316f9fc2ee1488. |
| verified-source | `0x79cd70284ed78fc78e459bdff06a06177f7375d9` | BatchCallAndSponsor | 55 | 55 | 5 | 98% |  |
| forwards-incoming-eth | `0x840c0aa3e04af730edb108482e44f21de09ceac9` | AdvancedEnjoyor2 | 52 | 19 | 1 | 0% | 16 of the 19 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x97e7e0b66c5d32fb873be6455557e4342f378477. |
| verified-source | `0x31c934f4db134d3110e963044836d7a89609b783` | CTOCDelegate | 51 | 51 | 1 | 76% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x955d84139e7621bc571b117d8eb5d28a4a222c6f` | TKGasDelegate | 49 | 49 | 45 | 94% |  |
| unverified-source | `0x0a24b848b27117581c1cb2c3002cd317e47694dd` |  | 48 | 34 | 1 | 0% | 33 of the 34 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xdfcf191d5c948af5e1a641eaf1ea1eaedaa15ce0` |  | 48 | 5 | 1 | 0% | 5 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 5 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x651e2f98ede5c7cad5f15628b8036bb9d0bca615` |  | 45 | 45 | 1 | 0% | 45 of the 45 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xf9b681edbe2260b5e508c78ad56878432cd548fc` | TransferDelegate | 42 | 42 | 3 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x05ae73c5925d843864ae6f261f3175de2ebcd963` | RelayAdapt7702 | 38 | 37 | 7 | 82% |  |
| verified-source | `0x612373d7003d694220f7800eeaf8e3924c0951d3` | CaliburEntry | 38 | 38 | 38 | 0% | 1 of the 38 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xed4b70b5e78a11070bdd4fcea96ec18c1a8798e3` |  | 38 | 6 | 1 | 0% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x2d36fa3b1279eecaa198bacbd578bb4dbe139953` |  | 35 | 32 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x535023ed14a1862444ec29d0fe07cf3092c73bc2` |  | 34 | 18 | 18 | 0% |  |
| verified-source | `0x68556d641d419817b3a8ddc9418a84352c93fb95` | EIP7702Contract | 32 | 32 | 1 | 31% | 6 of the 32 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x3516d8db77e41319011f4265cd61e743e9b9822c` |  | 27 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xb55387309203aeabb56339da3c4c0fa3e7a04a96` | TransferContract | 26 | 26 | 1 | 96% |  |
| verified-source | `0xe40ccb2d94975c51bff0c004efdfd9b3a5796fa4` | SmartWalletEntry | 25 | 21 | 21 | 0% | 12 of the 21 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Verified on Sourcify; Blockscout did not report it as verified in this run. |
| unverified-source | `0x33f0c2f0f2377df77349bf2818c88123fcc645dc` |  | 24 | 1 | 1 | 0% |  |
| unverified-source | `0x27bfd156c8c0df64e6a863c589dc9593ddac3ee2` |  | 23 | 19 | 1 | 17% |  |
| forwards-incoming-eth | `0x1bcc6b722dd35072823ea7f80b50442aaf57aac5` |  | 22 | 22 | 1 | 100% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa7c91c2911206de0d3054372d6af188fb11af07a. |
| unverified-source | `0xdd19eed97b6d55582fe51c6ea9172cb175b429ba` |  | 22 | 22 | 1 | 9% | 22 of the 22 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x08bf3aa11cf3063ae49c9383e74eb72b3329aa24` |  | 19 | 17 | 17 | 0% |  |
| verified-source | `0xc3c89ff8589644332c916d9c6ec2883eb69d44e5` | FixedOwnerCollectProxy | 19 | 15 | 1 | 26% |  |
| unverified-source | `0x4f577087064ea4b5cf294d44cfd56275d9d1ed18` |  | 19 | 3 | 1 | 5% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xda98669de7f4c4d5c2e41baf12574a67ecc25619` |  | 18 | 5 | 1 | 0% | 5 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 5 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xca11bde05977b3631167028862be2a173976ca11` | Multicall3 | 18 | 18 | 2 | 17% | 4 of the 18 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xdbf7b773c75edf36553c05bc36e874d66d3fc520` |  | 18 | 1 | 1 | 0% |  |
| flagged-by-research | `0xb6da1852c218d74257593126fdfbd20f0bceb2a8` | Porwarder | 16 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x5a7fc11397e9a8ad41bf10bf13f22b0a63f96f6d` | AmbireAccount7702 | 15 | 13 | 13 | 27% | 2 of the 13 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xfe593c393bae5aa57c81a15c20810df99c40d70d` |  | 14 | 14 | 1 | 0% | 10 of the 14 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x343ba89125228f99f3f8afaf8d52e5add227627b` |  | 13 | 4 | 4 | 0% |  |
| verified-source | `0xa2c6eb5f4095a19571a206f39612faadbbe702cf` | UxuySmartProxyV3 | 11 | 11 | 9 | 82% |  |
| unverified-source | `0xa18f2bcf68d487bc8cb3a112276359dfc49ec247` |  | 11 | 9 | 1 | 64% |  |
| forwards-incoming-eth | `0xc92281bf741eeaabf8e521f875a7025aec40e58c` |  | 10 | 10 | 1 | 0% | 6 of the 10 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xc1039cc85bb9251d5168a689a1a1b9babd9c9f23. |
| verified-source | `0xcc0c946eecf01a4bc76bc333ea74ceb04756f17b` | TokenPocketSimple7702Account | 10 | 10 | 7 | 50% |  |
| verified-source | `0x3e515544f8d8293b0a353e10ff3b7ca03b52f35b` | MinimalAccount | 9 | 9 | 1 | 100% |  |
| verified-source | `0x8ec40fbf614141e8f914f95a4580aa9e61706fda` | StealthIntentAccountV2 | 9 | 1 | 1 | 0% |  |
| verified-source | `0xad9cca330a131cd3bf3886db21d734ec60ab3076` | BatchCallAndSponsor | 8 | 8 | 1 | 100% |  |
| unverified-source | `0xdc86dea6ee5a9d4df5b6f4ea8f469be4c1aebc3d` |  | 8 | 8 | 1 | 12% | 7 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x54bf93ee1a08af3c90c1cf9973d6e95be9ef65d7` |  | 8 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xb544282ddc2906de7f610e54e08e4f568997017f` |  | 8 | 7 | 1 | 0% | 2 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x09dd8004caaf1b3a5654ec5dfd888e04916b1fc3` |  | 8 | 7 | 1 | 0% | 7 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 7 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xdf1990dd3dcb49cf27efc4979eca8688be2ab99c` |  | 8 | 8 | 1 | 0% | 3 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xd208fcea4077cb1bfc7d4e7d3d45ae28de430c6b` |  | 7 | 5 | 1 | 0% | 5 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 5 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xe73d866b2acc6f93476a722ad2d26c89104d360b` | SimpleCustodySponsorV2 | 7 | 7 | 2 | 43% |  |
| unverified-source | `0x8af0e573e5ffadfb0aaaf8703a573b46d68b2fa1` |  | 7 | 7 | 1 | 71% |  |
| verified-source | `0x000000004f43c49e93c970e84001853a70923b03` | Nexus | 7 | 7 | 1 | 100% |  |
| unverified-source | `0x2c3cbe3b2cf2015602045e9b4b0f180897b369c1` |  | 7 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x14eb85c766a24fa18a2008d9d2ba69344830e938` |  | 6 | 6 | 3 | 83% |  |
| verified-but-upgradeable | `0x7c27e3aecbf42879b64d76f604dc3430f4886462` | EIP7702Proxy | 6 | 6 | 2 | 100% |  |
| unverified-source | `0x575456fa1004eb5c6331cdbbf9f0e5acce5d87be` |  | 6 | 6 | 1 | 100% |  |
| forwards-incoming-eth | `0x3c082ada03d40e3f8f81869f6189894f28d64dc6` |  | 6 | 6 | 1 | 0% | 5 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xc9dc9a3ce543a67b0990367dc8d9bb1d61991890. |
| forwards-incoming-eth | `0xcd7b35a913dff15a364e4611d2db1cfcb179ae5b` |  | 6 | 5 | 1 | 17% | 3 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x07b26e3e228778b6c132b1cbaa9a716f72bbf05b. |
| verified-source | `0x4986579bcdd269b3f3c51eb0954114b2694afcf4` | UDABatchExecutor | 6 | 6 | 1 | 100% |  |
| unverified-source | `0x07241d6ae14a6605e12a5febc187885d91b40da0` |  | 6 | 3 | 3 | 0% |  |
| unverified-source | `0x5fd17a5bd0092bf867ddc081657c14ecd62389b5` |  | 6 | 6 | 1 | 0% | 3 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x260b14eed940039ba19ee654b873d07588f29e92` |  | 6 | 5 | 2 | 0% | 4 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x404d418c751c25104d86ae70bc0aae2057f3007d` |  | 5 | 5 | 1 | 100% |  |
| unverified-source | `0x0000048a98ed27a0edc3f19cc52056b39b60419f` |  | 5 | 5 | 1 | 0% | 5 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 5 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xace5081c47510c85c4f78c6ec42f2b2351a3c7f2` | SupportETH | 5 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x74f2b03fdec0e9cc35aac867c67bc938233088fd` |  | 5 | 5 | 1 | 100% |  |
| unverified-source | `0x532ba46934e877585b293d582ab6a6b62f0cee44` |  | 5 | 5 | 3 | 0% |  |
| forwards-incoming-eth | `0x183cb0f9b078827fc94820ff55b103dd6f75ac53` |  | 5 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x54e5515244d7c542a642fb0ffbb71228dfde9244. |
| verified-source | `0x74b02e949024b3cc3473215a6175de48b90c92f4` | UniversalExecutor | 5 | 5 | 1 | 80% | Verified on Blockscout but not found on Sourcify. |
| forwards-incoming-eth | `0x399fbfea9fce84e57976c5c57d6ce7725a7f96f4` |  | 4 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xf37a277d125f8d5b690f2078dd97bbc9aac1ad4c. |
| unverified-source | `0x87dc58542dbda22af93f122f289969b3cf7609b6` |  | 4 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xfae8c7c7d6b69a020d686dee4877fc7b7700f426` |  | 4 | 4 | 4 | 0% |  |
| forwards-incoming-eth | `0x77f64403a328ffd675bc12e18bff559242a7f510` |  | 4 | 4 | 1 | 0% | 3 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xa61919b4591110c344b3c7fb231dcb4e2df10e8a. |
| unverified-source | `0xcc1b2113c8775c545660a8ac0bebe425da12f938` |  | 4 | 4 | 3 | 0% |  |
| forwards-incoming-eth | `0x9be4602f79393b1e5fe22a1d9d796dbd58c13b22` |  | 4 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4865fa14f4188964906ff3f91904ac975259794a. |
| unverified-source | `0x53e3ba12677c461939ef60c94abe33d8a833da10` |  | 4 | 4 | 1 | 75% |  |
| verified-source | `0xb2fe786ec2584bac0217251cabc485e0b1116a9e` | AmbireAccount7702 | 4 | 4 | 4 | 75% |  |
| verified-source | `0xa58588fbff536471a529833eb7fb818d7287844f` | ETWallet | 4 | 4 | 4 | 0% |  |
| verified-source | `0x4cd241e8d1510e30b2076397afc7508ae59c66c9` | Simple7702Account | 4 | 4 | 3 | 25% |  |
| unverified-source | `0xc28520a80bdac55ed4a6b9e49e3dd94679c08eb8` |  | 4 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd3904eccb51e75e8e3b902dd81fe080d0759b295` |  | 4 | 1 | 1 | 25% |  |
| unverified-source | `0xfe8abbd9847af7b02ff9a43eab797917f2140e3f` |  | 4 | 4 | 1 | 25% | 3 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x14f01bbaa1dcff8f12bfe1cd54b58a7ebe211b29` | BronAccount | 3 | 3 | 1 | 100% |  |
| flagged-by-research | `0x540fe9bec2470e93aa911906eb560ad6647612c2` | CrimeEnjoyor2 | 3 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xfb1b8fb55d1aabeb96bc1c36a9754b28e46a8b6a` |  | 3 | 3 | 1 | 100% |  |
| verified-source | `0xb24043ebdc72ddc1923ec749cfbdfbeff3fc82f6` | HinkalWallet | 3 | 3 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xf3ed64f43472c1ccafd3afa7a3aafe0fde783141` |  | 3 | 3 | 1 | 100% |  |
| forwards-incoming-eth | `0x3ae1f70cf6da80955936f5599d103fcf62162d10` | Reconstructed | 3 | 3 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x43b18f8fb488e30d524757d78da1438881d1aaaa. |
| forwards-incoming-eth | `0x51fa1cce1c8b11dd89a053544d02c71c275cdec8` |  | 3 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xd52573f6d4f68d8e7f8fe2ed50a1023c5f6fe82a. |
| evidence-missing | `0x00000000228a69a77a83bba0d354505b8d17dc65` |  | 3 | 3 | 3 | 100% |  |
| verified-source | `0x3427a6911210aac809e6d0bfeea6dea570c9bb58` | GaslessDelegate | 3 | 2 | 1 | 0% |  |
| unverified-source | `0x1eaac9b1ef52cb538972d510251ab78c09c571d6` |  | 2 | 1 | 1 | 0% |  |
| verified-source | `0x00000000a51ce3b898b509d2cbf852f25d08080e` | BatchDelegator | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x50e8e9c7638286137c18b2edc6bfad36c6bbe66e` | Executor | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xf0cbf4c8cfa4133a510408e9460a615f52e9aafd` | SmartWalletDelegate | 2 | 2 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0xe3014e9ab2739adef234b3829c79128746160178` | Tangem7702GaslessExecutorL1 | 2 | 2 | 1 | 0% |  |
| verified-source | `0xe2aad4ae4eda149d9eb8bc885529ef2ee04f62d7` | BatchCallAndSponsor | 2 | 2 | 2 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0x80296ff8d1ed46f8e3c7992664d13b833504c2bb` | WalletCore | 2 | 2 | 2 | 0% | Verified on Sourcify; Blockscout did not report it as verified in this run. |
| unverified-source | `0xd00e628a486a7d48471e918623332de5b98e0103` |  | 2 | 2 | 1 | 50% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xc29982d94f0202dc38e32709fdc6a006e317667f` |  | 2 | 2 | 1 | 50% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xfda7ea978995f82de4b84393fbe8f5d0d3ba41ba` |  | 2 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x69d016bcdc926b3719d6e1c239e0d3a5fca43c20` |  | 2 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x6c48d8ae9107d3c91b71e09f57282505d19c4123. |
| verified-source | `0x9c24f8c2980f3e99836b9e59cab0cdfe103db8e6` | SmartWalletDelegate | 2 | 2 | 1 | 50% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x2b33f53bcccb7b9d6655826d7d9f2e599c510b9f` |  | 2 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x16005720512dada49a2e0a29010719231b2b14e2` |  | 2 | 2 | 1 | 50% |  |
| unverified-source | `0x297e89dcb76d7b1716e1b7a1ee2198cbca7cc2e8` |  | 2 | 2 | 1 | 0% |  |
| unverified-source | `0xb9a31ea25df400bf7fb7019bc8417307e8d88c03` |  | 2 | 2 | 1 | 50% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x918481243ebe6fcbb05cc0361611379a3b7c5dee` |  | 2 | 1 | 1 | 0% |  |
| unverified-source | `0x3159aab88ca9794e6a2e08a4f7a1326da5c9bd3c` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x5482fd1caeec1edd6d771ff19a491846ca06d730` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x13e00e089f81ad9f36b655c9e9a07c6bf1489a5a` |  | 2 | 2 | 1 | 100% |  |
| verified-source | `0xa16ab1af10c6e72fa7dc200de2d1a96e0845638d` | Sweeper7702 | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xd4029f06cd24ca9237eab6c2827b9408ee305bad` |  | 2 | 2 | 2 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x3b7f030bb3b906e949452daf3259e632eed5ca97` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x4182d1c577dcee57b72993ff35926cf84582ab48` | Support | 2 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xafcb961705096d3da39ba304cad42f5165d02e67. |
| unverified-source | `0x843469f223bad7ca390a8b6137c4f87955b97568` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0x80d95b9131883cbf4ec56ab7f2d96e23ae9a8b5c` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xc645bec6d909e18f9984f6c74908ad74afe90f31` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x20c98d704ae6bd60036b41c264df04c8edc5a58b` |  | 1 | 1 | 1 | 0% | None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xf1335e518297da95b8987b0ed37d973fa74fc63a` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x487db2fd20522c4a3ed542249483d9a12de66b1f` | Simple7702Account | 1 | 1 | 1 | 0% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x165885f2cf03eae6fd54eb47aca83d6a4be172de` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x3cf32d4d57e91e0a1c3658884040889dafbe5103` | RewardyDualEntryAccountV3 | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf456464cd3ac63e94e122a88ec8d2bb9605d3823` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x92e0eff1046ba2c2de30eaa8bfdb18f558e01d20` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x034304c387dd5bd1d129ccfc26680a8d2594db2a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf08c3c330c007c7a49606f8aae1e23214651c835` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5165bcd80c6314289a75dc5fae307f324a351e36` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x8c1c01b006e0cd0ac8b062b4b4c5c0202152e58b` |  | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x577add4329e965f12eb5e2f8e172649ec3edad80` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xf7f2d6b66e94cfc9146dd03d7834d43ee15ce8d2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9b93ae5ac793f537b7352eb9514a91e92df0f940` |  | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0xe52119dffb01e80c5df943cb1b9cae47af0c4b4f` | Wallet | 1 | 1 | 1 | 100% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xf09e5e704d8b705cc47898ec3b3db1a6a895fb74. |
| unverified-source | `0x81e665a2d9099c726071566e0a2061db28e82701` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x45126d6de83cba2d2cb01cd6aba6a6063accf079` | CryptoPay7702Account | 1 | 1 | 1 | 100% |  |
| verified-source | `0x3d965cfdda791589ccab955498d509f2f7e30b79` | Atlas | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x72f116ef557fadff18aec2c5c64fd264d0390dcc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5d5f27872742a38745e9563f3b02f34982887d7a` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xea76c824b2d3db364755da805b38d326a98f5653` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc938ef5fd370b25d3eb688a99445fab9a0f08da1` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x6d154b2eccaf6c9d2ae0d07897d4cf522ecb2e93` | ExecutorV2 | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xa9667bdeebcd21bd4a3792303bddf6fc219ef534` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2deec9fb2ef4fb919ea57d472db1aa7576ba2b50` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x80287e9ec65e2b809218df94f7c8720488137230` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb8a040d057b0ee2d83043a24c8b55fbcb7ce2af5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x06d01d6f8fa7cce32a5e42ca46f32f7682e0ef83` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0f7afe84bd52d16412f2cd7e2bda85447f7fe8f1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x97c019469de4e87d7938643ec165aa2895c7cbab` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xec02e13989eb5fcb922953643290a3618d0959e5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x55eceb4a40a9d371fcefb28e0b5b924c71930f6c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x019e2934ac9ead807caf9bf84cc38bf575e9aa38` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xacb8ff472db30955ab729edaec94a88efb77b0d7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x11dbe14628c248b616eac515820dfa3bcd63bec7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbdca5bf9341683d5230206f85dc096a825692593` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xeb7ed7090005239db513c0c6b4f0e712765d19b9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8ce0a27af1c5bc5077fc753980f8b4dd817e9d67` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xeb5085a9c1027c44834283b4278d4e45e3c07156` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x395b12e3a6735f2113c73e821996be9c4ab7a761` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1f0ca277012e2dad7f64b9cc1c136e574e1b3568` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x60bf9071aaabe220b0f16066d1178e0c980e1260` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x40b5e76fa8854836d27fd3179422196f47e5ecf2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x78ef972c87eb4287aa354d28729db7553d05d25c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6d7ff1a17f20d78111579c5f55f1005c630015b1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2e5a86000885f11a56b85411aed243c9cd62fb6c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfb27a2e008fb57adef1c288ccf9c755de9d5449a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xff9b37c5065e48b6084e6472b31ea33bed95e2cd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3cde77ccdfe21d5ff03ec6d4ed6e84e84a0fcd10` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3b8841df699cbd884c4a8d686c6bd8b1c86a25e4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa220e2f43acc47fbb0ceee8cc39e2f65a29ce08f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x520e94c6931eba003b0e175684a204b3e878aad0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x823b61713a1983aba0d6fa64467d6dd5f2a7a2cd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x95dc2b455dc9b27fe3bb1a5c0bae5466a07ec4a3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xede01e76e5aa09b0cd173cda6097bbf2aff648fc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb83d2bb07048496a4fb31f42246ff3e100016aae` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x84cbaf08d582df22ff46d88184cfd7a42ce20f81` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x71fa852edab7e7df371bf1342b8bc0dbbadf2787` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa5507d1f5e8efc302da07799ff6875ba33a67420` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf5a09acfabe51cddb8e4dbf641bf52021b06249d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa7f13641fe6ae275c1e81133abfb9336d7663538` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x49ba27aac6ac6217e20491001f704aeb91d92f5c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4e0f3d1020d947d293affa1b977372e9260e3389` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x78e2d7d9069e6672c20d7df3d17b9bdeeec3d963` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5842bd1a6703230f4f1e1417a6c75d6c6cb4c3bb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcee924c5bdb63088ba6de5b0c498b66bb7d661ff` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8ecd558ed0e5226da6ab56fcaa3526734b14f3f2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb5aaf26401f96acf9e93df08cffb8ef033acce82` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8bdaef30c3dd5597db7f144cc935834a965cfa4a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4f4805c1bc0e2922081b79aa0eb3be3d3e06ba9a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3b8fbce93cee7411172f2bf6a39274239b0a7822` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0fd6ba570b33039db8262750016344bf5ccd4ba4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdef5e836ea9f0247a3a6acbcbb8af931a5d188d1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9dfdaa573dfa5cc69131502e1a0509673861fd2c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xed260c736b960e324f7e9cde6b095df284f6cd5a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x52dd347d3ebf988ca186cf56bda2b66047f55aae` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x797193d3ea143520843120d75fa575502f3e0ed7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x10b04bc3b0bfd8877d96432c18ebb20761c6a78c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x50b69306eeb7ea61c8650ffcbb1c510e9c119340` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3ee5a138dbeb31eadaacded524b2ad6f4bb025bb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe1453b64c8af597979b0db3b5850f852377f8791` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x51452dee6c750aa4fa66bfc51b08ed8c760d50e7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6c6cccca1922de2e9e6d7880f287fcf0622237ef` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb82bb235631646167d32b76aa45d3b9804390646` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x38997bc1f086f919da7932d55cf8f7606843bac5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x402bb47ee143ba21826035ec4c1b51ad587ea9cc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdf8cf64a7a62905c083e9df66545fd33eaac09c7` |  | 1 | 1 | 1 | 0% |  |
| evidence-missing | `0x4aacf559e3e7ed62d1b73ac81b5f5109404aebd5` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x841006ac491fd6e7be35d8e7e58e4d937c60be44` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf23fcb5e4bb1378f01bdd3f0c347a41f4654d40b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb632c3a5d9415f7a072d9f1988abf52575895f9a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd279da37f6b12349bd77e62d58104c23f6694e8f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x131f109f413d1a5c91f24df62c4090091d53129f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd62c4896dd290f644c8fe7584a7fd6dc337c49ea` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdc2692e8957b67126428b514dcad0cf067c16c49` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4ba77889ec118361a308b8f599b94f0a87f00672` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x861ec976d8c6d51082282501ef0480cdd1fe8302` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1047b7f96a65b56f66c9b01b9fd23386c82fb54d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1adc742dfe84c204d12d0ffab3997217fa83db10` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1b372d76bef45ba768a8071264a482345a08d0c2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xffcb2385fb8514607d17ae2de6cbedd9bc805a6a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe14c8d7795c2034ce78b84ae65c97bbd2185411b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdd23365291659cf8ca317e237e56f88045856fab` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8757d2d640735f3412ba8afcb314f1e1eef05ecd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x307e00cc1539154487d327f76d1d78d9eb18f0fe` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcfa8c847706ffdc8ba000f55ba2f3a51f176864f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x71e02b28cf9749a62b6b2c607cc4e0feb5bf55cf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe647f54595c1c1eb84ee91b86de8c02e164c26f5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2d22b1a39caf517307700c2df44d7b4ea0439a33` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x38c0d8b6fbbb8c242c6541b2d55fd586c4740160` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3d660e6d38095973c5c04694f23d807da50c13c4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0c7a81fed62a61886358656d8735e56476bc7deb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x540596679000af41a5c734657f43bf31284337fd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x760a4bd46faeaabfb79a50464359821996afcacd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc402ed424062258009472975388e4784b38a43f3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x069619cc79971dc8ec0f4d1378cdb14b50cb3198` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x8d6220c9961e8dd1844108c854f514e120226e20` | AmbireAccount7702 | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5238a6fe32135151872689802d87c5e53f1a9060` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xa644b40eb6991f888c4165a887c9c05421809431` | PeniwalletV12 | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbdec1ad2fc0f326b219bb3d45416a20214b12112` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2b0f06f7717bb606d0c7cdf0df3960c980be0c52` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xeb22a9d52f13d3887e358b4c28ad13ee90d2f0ab` |  | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x45e87d68ff89dd2bc7729a86e776af9393ebf845` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x89fc1e38e17539e681b878eba80ba4500e12db26. |
| unverified-source | `0x709a519eb51f7153b7560a4aa7033ee4ff45a907` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x051032b179be32d2028f0a70cf36a8a5e5f0d19e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf12286e6f4f9970146ce5239f143b2c335e417a0` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x2bc40db331f9f316bc9c9ed4ff8014300af79228` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1a4cf52d0e19c3c5075aab41c64661236d3cebe8` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x35e9a11292e8e9e2815cbff661bda7409937658b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x316da95189ba7d13b0b27026681b06f03149e6e1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x447ff2f127d211befd0f35908af179d8d054d14f` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x0b429d3b676234299cd06d6365539b59c8627ad1` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xc1fef1eca58407ef4c1dff998596f7e1d2c7e58b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xbee567defb7ecd6c96a375b1f74cf2a894e7bff4` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x5cbcf67ac9530ef24be6ad6f9ae870be0275d532` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x86dd7fdd4207bb569b822ca80e8ab46d7dc6c0e5` | Safe7702Executor | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x9db1d75b586ee41ddf12eba892a2fc6062a7cd94` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7103ca2734b5381ef731a3a49445d22f47362826` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa2151e1e4d42765526c61a254029c12b5554fd8d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4bec71320d12c043c9b55bbb6a28bc75f84fddfc` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x61e6b388daa307b25126382a4d56878bc9702a80` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x8df8cb48c21d72237df017a8903cb8e57f442ed9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xcef0aae916299d22464823b5e5d170f38abb90d7` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7f5e7be05b97283466ea940bd7dcaada1eee9208` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5feec5f7ebcc8798b54883b4b415c299262fc5f0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd11b11ab09aa9dd9637b927e9fe1055fdf5043b5` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x682222f95abf50311ac192977d12054e556252da` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf685af74843bca91095e53d7b4211bb1f77fdabf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xff90ad104550150795d4d4077df7230d2e92df13` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x613fe7d7d35c2e085a4020f38a7b00fce18a1ef6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6b199e2ef5724e0eb4d266f532c50a957bf063dd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa113fdfe335c0a72f763d254db85a4100976b3cb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x795a28d3e584db5ddb2c5f352fd4bb4fa6e46b60` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xba76fa76632ad349467303c80be4590d392638a6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x769f2c7184ce436171f87ab2105f4a3d64f3559a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc27c90e2471494874bc07ca296ebe0f0e5bb366b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x05f71d68359197ab2baed2b39b038076d5f0961a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x2c2233bb658b36e79ddb94349e82ea0a013bc3f4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x43b10002407cc2ca816afac3a9844b719040a357` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0628e7ad3d6bdeb5cf80f36941d842d8450ba4b8` |  | 1 | 1 | 1 | 0% |  |
