# Latest window

Blocks 26648321–26655520 (2026-12-17T06:38:59Z to 2026-12-18T06:43:59Z): 28726 type-4 transactions, 53690 authorizations, 292 targets.

Share of authorizations by grade: **unverified-source** 34.4%, **known-malicious** 30.7%, **verified-source** 23.8%, **forwards-incoming-eth** 6.5%, **flagged-by-research** 2.8%, **no-code** 1.7%, **verified-but-upgradeable** 0.0%, **verified-forwarder** 0.0%

Signed by 34323 distinct accounts. 847 of them signed for more than one target in the window and produced 7181 of the authorizations. Share of account–target pairs by grade: **unverified-source** 41.0%, **verified-source** 34.2%, **known-malicious** 19.9%, **forwards-incoming-eth** 2.7%, **no-code** 2.1%, **verified-but-upgradeable** 0.1%, **flagged-by-research** 0.0%, **verified-forwarder** 0.0%

| grade | delegate | name | authorizations | accounts | senders | nonce 0 | notes |
|---|---|---|---:|---:|---:|---:|---|
| known-malicious | `0xe6b97aa1490c93c28a14d86c13c9dc9c950643ed` | Poisoner | 12761 | 3376 | 1 | 28% | Verified source on Blockscout carries a comment saying this is a scam contract recreated and exposed by Wintermute. 1 of the 3376 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x0bcbff74764ca86325f0a3acfc3ded47f2e7f9be` |  | 5551 | 3622 | 1 | 62% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| known-malicious | `0xc43b6c6a43e5760a756a67756b2155c7fa735310` |  | 3695 | 3695 | 1 | 100% | Flagged as scam by Blockscout. Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x04ed22293ccc8763c6cbc6d005c4456c538338dd` |  | 3020 | 2980 | 2 | 99% |  |
| unverified-source | `0x2d4b708594e4a349adc9e5591640646118421b73` |  | 2963 | 2956 | 1 | 37% |  |
| verified-source | `0xd2e28229f6f2c235e57de2ebc727025a1d0530fb` | Biz | 2086 | 2084 | 18 | 80% | 4 of the 2084 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xadcb814812ca5d40d44d70917fb4cf945bf45b9f` |  | 1615 | 1588 | 178 | 25% | 63 of the 1588 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x67b743f3642f7cc863c823c6708708d039f65be2` | PackedPayoutWallet | 1506 | 1506 | 1 | 98% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| flagged-by-research | `0x84d05511614272694d3a9cebe896514dbde51f40` | CrimeEnjoyor | 1456 | 2 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x333333320bb4a0345a7a102c49c72b37647aa088, 0xbf97548b59df76419790379d99a7efc2c0fa8d34. In 2 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| forwards-incoming-eth | `0x8a67b5020ee254ef48e3b6a04927f39baf7e408a` |  | 1443 | 37 | 6 | 0% | 37 of the 37 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xcc04506d439d338bde8ebbb074f17a54b7673b95. |
| verified-source | `0x0000fb7702036ff9f76044a501ac1aa74cbab16b` | UniversalGaslessDelegate | 1327 | 1312 | 74 | 90% |  |
| unverified-source | `0x2e623468c560072e91d7a94a1dcb2eefbdbe69cb` |  | 945 | 59 | 1 | 0% | 58 of the 59 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xb94b392b61c16ddb7118849d4970570c07f75dd1` | Tangem7702GaslessExecutorL1 | 942 | 548 | 1 | 11% |  |
| unverified-source | `0x34fff33dc9c0ead473a1878923b3858d8ed04dfb` |  | 920 | 654 | 1 | 12% |  |
| verified-source | `0x000000009b1d0af20d8c6d0a44e162d11f9b8f00` | CaliburEntry | 899 | 890 | 30 | 89% | 2 of the 890 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| no-code | `0x0000000000000000000000000000000000000000` |  | 896 | 738 | 181 | 1% | 465 of the 738 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Delegating to the zero address clears a delegation (revocation). |
| verified-source | `0x63c0c19a282a1b52b07dd5a65b58948a07dae32b` | EIP7702StatelessDeleGator | 866 | 831 | 435 | 16% | 14 of the 831 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x2e13de8763a53a6af340930fadcad966ee79c845` |  | 799 | 200 | 31 | 0% | 164 of the 200 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x63e2f0bf6966256dad9c590de0fb68acc81c1f51. |
| verified-source | `0xe6cae83bde06e4c305530e199d7217f42808555b` | Simple7702Account | 699 | 671 | 36 | 94% |  |
| verified-source | `0x69007702764179f14f51cdce752f4f775d74e139` | SemiModularAccount7702 | 626 | 617 | 24 | 55% | 10 of the 617 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x7bafbc8c81159fddf5e1b825d7ba88de0007e40a` |  | 569 | 254 | 1 | 49% |  |
| verified-source | `0x7702cb554e6bfb442cb743a7df23154544a7176c` | EIP7702Proxy | 515 | 514 | 229 | 34% | 2 of the 514 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Marked as malicious on base, optimism (not Ethereum) in the Huang et al. (USENIX Security 2026) artifact. I have not checked whether the code at this address is the same there; treat this as a disagreement to look into, not a verdict. |
| verified-source | `0x69e6bd1c4082403fc7917a61f6216552fc1a541d` | WalletCore | 450 | 443 | 15 | 85% | 3 of the 443 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x77021100bd87b7008e5e1989d0eb38555d0d0000` | SemiModularAccount7702 | 425 | 413 | 22 | 55% | 37 of the 413 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xd6cedde84be40893d153be9d467cd6ad37875b28` | Kernel | 300 | 296 | 43 | 97% |  |
| verified-source | `0x4ab2fc74914a30567715ada7eec783a1c10ef683` | Eip7702BatchExecutor | 291 | 281 | 1 | 91% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x75c391310edf24577f53f47c4ae189bdacebc13e` |  | 272 | 220 | 1 | 1% | 104 of the 220 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xc3d695ce8e442d6371f1d70fb71bf0bed54fb634. |
| forwards-incoming-eth | `0x293b175e89458db63c0e47d650ea4640b16d3792` |  | 260 | 26 | 1 | 3% | 1 of the 26 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4687239ed32da83ee49bd783094c80cea0a320d4. |
| verified-source | `0xcda3577ca7ef65f6b7201e9bd80375f5628d15f7` | Collector | 248 | 248 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x8332a5c2f00ab7e20c53210be2192aea7bdc77f0` |  | 248 | 179 | 1 | 0% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 176 of the 179 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xbf97548b59df76419790379d99a7efc2c0fa8d34. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| unverified-source | `0xfae97598dae4e81356379e5b8c6141587dea29ec` |  | 242 | 238 | 2 | 3% | 8 of the 238 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xff26b51fb5a6420453f362e26dc5e3d5adbfa208` |  | 213 | 213 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x6c35fbcf24e57e5aa2e3aa2ca82e052499d02cf8` | TokenPocketStatelessDelegator | 202 | 200 | 71 | 56% | 2 of the 200 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x03a8a3ae0b496f6988f467798beb60bd3c81f4ac` |  | 194 | 138 | 1 | 1% | Unverified, but its bytecode is 92% similar to CrimeEnjoyor (0x84d05511614272694d3a9cebe896514dbde51f40) and exposes the same function selectors. 135 of the 138 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x8863786bebe8eb9659df00b49f8f1eeec7e2c8c1, 0xbf97548b59df76419790379d99a7efc2c0fa8d34. In 3 of those, the receiving address is written in the delegated account's own storage slot 0, so each account can carry its own payout address. |
| unverified-source | `0xf12286e6f4f9970146ce5239f143b2c335e417a0` |  | 173 | 18 | 1 | 0% | 12 of the 18 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xca11bde05977b3631167028862be2a173976ca11` | Multicall3 | 166 | 165 | 5 | 94% | 154 of the 165 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x43af75a6d6630a3808f51f6bcb2bbf52f579d3c2` |  | 162 | 46 | 1 | 1% | 35 of the 46 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x000000005c84f8fd50b21cac312528a64437030e` | CaliburEntry | 158 | 155 | 68 | 49% | 2 of the 155 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xc8f832506122bda2caf3217ff1a1367262c5d41e` |  | 151 | 150 | 1 | 0% | 147 of the 150 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x24b576bc271823bf9c24be627b4363b9b00191e9` | HermesDelegateV1 | 147 | 147 | 13 | 90% |  |
| unverified-source | `0x0f9fd457c12999245c2be5645ab61e10f787c72a` |  | 140 | 140 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0x85bb292af8ab89645aaf552869c15c768a5f99e2` |  | 134 | 134 | 1 | 1% | 134 of the 134 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x7785a22facd31db653ba4928f1d5b81d093f0b2f` | BasicSmartAccount | 107 | 36 | 4 | 15% |  |
| verified-source | `0x1f74b4339990db761bc0168f20d294a3a141497e` | RelayAdapt7702 | 105 | 97 | 32 | 90% |  |
| unverified-source | `0x027f5eed8c0f8b9d8e68f60dc437175af7b52ff9` |  | 103 | 103 | 2 | 90% |  |
| unverified-source | `0xadcacc75356269cfe5b741635f93b1c77977e6d4` |  | 100 | 100 | 1 | 0% |  |
| unverified-source | `0x8a4fada4f4d499b01924f75b8e2501e35d113f87` |  | 100 | 100 | 1 | 0% |  |
| verified-source | `0x5ac4c3f3d60d9186baf971aa1bda7c3924adec4c` | Utila7702Delegate | 99 | 99 | 20 | 91% |  |
| unverified-source | `0xabc5b712e82ac85a4311eb3d063eee119e938b12` |  | 87 | 83 | 1 | 0% | 3 of the 83 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x5328cb0accfb156354710d3d04452963a17af63e` |  | 82 | 82 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| forwards-incoming-eth | `0x72980245b606c242b84e0fd1bdce409c921f1137` |  | 66 | 18 | 1 | 0% | 2 of the 18 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xeefba1c677f063c3b76b2a7d9b9387d114a77dd2. |
| verified-source | `0x05ae73c5925d843864ae6f261f3175de2ebcd963` | RelayAdapt7702 | 60 | 60 | 14 | 87% |  |
| unverified-source | `0x6ebd100d8fdf8e375a3d04e0e8294875fcc3cb65` |  | 60 | 60 | 1 | 72% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0x9ed18ba902951c16c2299ac234921380743a0a67` | EIP7702AccountLogicV2 | 60 | 60 | 1 | 100% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| unverified-source | `0xbfa5926b0cea0e2a027d9ac3b0e5d44cd771afed` |  | 60 | 60 | 1 | 0% |  |
| verified-source | `0xf9b681edbe2260b5e508c78ad56878432cd548fc` | TransferDelegate | 57 | 56 | 3 | 98% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x042b7c2b18823d494937f5e0279801cd5a8377c0` |  | 54 | 47 | 1 | 76% | Farm pattern: every authorization in the window was submitted by one sender, mostly for fresh (nonce 0) accounts. |
| verified-source | `0xa34e1e389097409aa65ff374af50b402e4a8f5c3` | DfnsSmartAccount | 50 | 49 | 11 | 96% |  |
| unverified-source | `0x09d351115e1d6ea9c7986142acd18ca4729532bd` |  | 50 | 50 | 1 | 0% |  |
| unverified-source | `0x3dc6af6942fc5512ffe59464793f9a9bab8f1af8` |  | 50 | 50 | 1 | 0% |  |
| unverified-source | `0xafd0facf28015a5612644ffaa327f09b51ab24f3` |  | 50 | 50 | 1 | 0% |  |
| unverified-source | `0xcec22768dfd3d5cafdc9639d26ed6a84e268aa98` |  | 50 | 50 | 1 | 0% |  |
| verified-source | `0x612373d7003d694220f7800eeaf8e3924c0951d3` | CaliburEntry | 49 | 46 | 46 | 0% | 5 of the 46 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x535023ed14a1862444ec29d0fe07cf3092c73bc2` |  | 49 | 22 | 22 | 0% |  |
| unverified-source | `0x00000fa7a1879c9f266841ded054cc4679d6913e` |  | 45 | 45 | 15 | 100% |  |
| unverified-source | `0x7898d4136651c414630e0df91cc2f34c27cd6a3b` |  | 44 | 44 | 1 | 0% |  |
| unverified-source | `0x205c743eaa91f8b8f676722292052bc7411bcad8` |  | 44 | 44 | 20 | 7% | 1 of the 44 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x60b82581a0f2ddbf0f2f3709365f9b9081b16eed` |  | 42 | 25 | 1 | 0% | 25 of the 25 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x269ba5e2d3c430c50178134652b3a948c8b9c307. |
| no-code | `0x0ed181c6810e4c897dbf6669240af5eef88d31cc` |  | 42 | 1 | 1 | 2% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Delegating to the zero address clears a delegation (revocation). |
| verified-source | `0x79cd70284ed78fc78e459bdff06a06177f7375d9` | BatchCallAndSponsor | 41 | 41 | 2 | 98% |  |
| verified-source | `0x955d84139e7621bc571b117d8eb5d28a4a222c6f` | TKGasDelegate | 39 | 39 | 25 | 92% |  |
| unverified-source | `0x2fe8985f710efe2bf5f1c6e9035ef9f21eb0a6d4` |  | 35 | 15 | 1 | 0% | 15 of the 15 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0xf48fb1a149d7aebba298b9217587e63732a95b8c` |  | 33 | 5 | 1 | 0% | 4 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa1e9d613ccecf9d97a1961a5e8a59b3b07a16d0e. |
| unverified-source | `0xb2ee04499fe670f0537902615bb35551180cc466` |  | 32 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x5a67fb3890093fb1e5fff2fd90bd4266ce0d5c6b` |  | 32 | 11 | 1 | 25% | 5 of the 11 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x1380ddbf66f7d79b3715fa0a9792fd959b0b2dfe. |
| verified-source | `0xe40ccb2d94975c51bff0c004efdfd9b3a5796fa4` | SmartWalletEntry | 27 | 19 | 19 | 0% | 18 of the 19 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 8 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x74caf5b391209b290064c248a0e71ff696cacc1d` |  | 26 | 26 | 1 | 100% |  |
| verified-source | `0x68556d641d419817b3a8ddc9418a84352c93fb95` | EIP7702Contract | 25 | 21 | 2 | 4% | 14 of the 21 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x55fb97cd4d083d1e990fc073b9ca1eb125f34b68` |  | 24 | 24 | 1 | 0% |  |
| unverified-source | `0x6da5f3cc16d1a15acb93abfb741f2ad12e038922` |  | 23 | 23 | 1 | 0% | 18 of the 23 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x5c706c656e6e5d7ec644634f1fbfef3681b8cf2c` |  | 22 | 22 | 22 | 0% |  |
| unverified-source | `0x74abd7dc7017f6ee00302f3cd2653096befd86bf` |  | 22 | 22 | 1 | 100% |  |
| unverified-source | `0x1ecaa3a1ff38217dd15a2803819722c827c5d13c` |  | 22 | 22 | 22 | 0% |  |
| verified-source | `0xb55387309203aeabb56339da3c4c0fa3e7a04a96` | TransferContract | 21 | 21 | 1 | 90% |  |
| verified-source | `0xad9cca330a131cd3bf3886db21d734ec60ab3076` | BatchCallAndSponsor | 20 | 20 | 1 | 100% |  |
| forwards-incoming-eth | `0x2a088149132c101f8120d157e9f34a172efab61f` |  | 20 | 7 | 1 | 5% | 6 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x60a83e1f37243594beea988a02dbb57194abd08f. |
| unverified-source | `0x6e476eb6226785c7145d2c93acbf0ca158a9459b` |  | 20 | 20 | 1 | 100% |  |
| flagged-by-research | `0xb6da1852c218d74257593126fdfbd20f0bceb2a8` | Porwarder | 20 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0x61e1115ce1ec5005d4d75aef30f2518572946fd4` |  | 20 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-but-upgradeable | `0x7c27e3aecbf42879b64d76f604dc3430f4886462` | EIP7702Proxy | 19 | 19 | 2 | 100% |  |
| verified-source | `0xe73d866b2acc6f93476a722ad2d26c89104d360b` | SimpleCustodySponsorV2 | 19 | 16 | 1 | 21% |  |
| verified-source | `0x8544e1d67ac134ce6642cd086cca98df3f0a4c3f` | Consent7702Account | 19 | 19 | 1 | 100% |  |
| forwards-incoming-eth | `0x9be4602f79393b1e5fe22a1d9d796dbd58c13b22` |  | 18 | 17 | 1 | 78% | 2 of the 17 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x4865fa14f4188964906ff3f91904ac975259794a. |
| forwards-incoming-eth | `0x1bcc6b722dd35072823ea7f80b50442aaf57aac5` |  | 17 | 17 | 1 | 100% | Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0xa7c91c2911206de0d3054372d6af188fb11af07a. |
| unverified-source | `0x28d4d58e1396fe888fa50c7e11ee598687a403ee` |  | 16 | 15 | 1 | 6% | 1 of the 15 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xcc0c946eecf01a4bc76bc333ea74ceb04756f17b` | TokenPocketSimple7702Account | 16 | 16 | 7 | 50% |  |
| unverified-source | `0x3516d8db77e41319011f4265cd61e743e9b9822c` |  | 16 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x5a7fc11397e9a8ad41bf10bf13f22b0a63f96f6d` | AmbireAccount7702 | 16 | 16 | 14 | 56% | 2 of the 16 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x27bfd156c8c0df64e6a863c589dc9593ddac3ee2` |  | 15 | 13 | 1 | 0% |  |
| unverified-source | `0x000d4c8bd3fcf1d03535d14aa41e7ef560709627` |  | 14 | 14 | 3 | 0% | 1 of the 14 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x709a519eb51f7153b7560a4aa7033ee4ff45a907` |  | 14 | 14 | 1 | 100% |  |
| unverified-source | `0x845fe315bfedd120565b5f801ab20e1957387a35` |  | 12 | 12 | 1 | 8% |  |
| unverified-source | `0x54bf93ee1a08af3c90c1cf9973d6e95be9ef65d7` |  | 12 | 1 | 1 | 8% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x53347df5d2e3f3df9426a98a3054a5d5075d5144` |  | 11 | 11 | 1 | 0% | 6 of the 11 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xa18f2bcf68d487bc8cb3a112276359dfc49ec247` |  | 11 | 8 | 1 | 64% |  |
| unverified-source | `0x07241d6ae14a6605e12a5febc187885d91b40da0` |  | 10 | 10 | 10 | 0% |  |
| unverified-source | `0x4eff4d390d89b2195fe3cb63b06731ae584a1375` |  | 10 | 10 | 3 | 100% |  |
| unverified-source | `0x2c3cbe3b2cf2015602045e9b4b0f180897b369c1` |  | 9 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xe2aad4ae4eda149d9eb8bc885529ef2ee04f62d7` | BatchCallAndSponsor | 9 | 9 | 3 | 100% | Verified on Blockscout but not found on Sourcify. |
| forwards-incoming-eth | `0xdc78583d3bb386b055174a485aacfed52ce3d37a` |  | 9 | 7 | 1 | 0% | 6 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0x11d92f0bdbbe98094595991bf5d3214252fdb662. |
| unverified-source | `0x16e98f4eed2eb7ad9baf8c897ab014e44cc0f3e8` |  | 9 | 2 | 1 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0x76cd2acfdd91f54a24e1aea8189c3d336580d36b` |  | 9 | 2 | 1 | 11% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x1380ddbf66f7d79b3715fa0a9792fd959b0b2dfe. |
| unverified-source | `0xafe1a55dc79a23860a233b04fd7eb1ac67825444` |  | 9 | 9 | 9 | 0% |  |
| verified-source | `0xa2c6eb5f4095a19571a206f39612faadbbe702cf` | UxuySmartProxyV3 | 8 | 8 | 6 | 100% |  |
| forwards-incoming-eth | `0xd208fcea4077cb1bfc7d4e7d3d45ae28de430c6b` |  | 8 | 6 | 1 | 38% | 3 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x01777888ab35e15a2cb5a815f6817245860bd575. |
| unverified-source | `0x2f95643cddc81f4b53aadbe82598b27457c49d33` |  | 8 | 6 | 1 | 0% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x00003b8a66e8322a527f0d17e154aece44a50000` | Mobius69sol | 8 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0xfae2949ad883e7685290bbb89180adce22c5118a` |  | 8 | 8 | 1 | 0% | 6 of the 8 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xc58e12339edf0c32dc780e831bc00027313f1f9a. |
| verified-source | `0x3e515544f8d8293b0a353e10ff3b7ca03b52f35b` | MinimalAccount | 7 | 7 | 1 | 100% |  |
| verified-source | `0x4cd241e8d1510e30b2076397afc7508ae59c66c9` | Simple7702Account | 7 | 7 | 7 | 71% | 1 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| forwards-incoming-eth | `0xd086d522c3e4e5b5545aa4c420ab1670718bdfa6` |  | 7 | 7 | 1 | 0% | 3 of the 7 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x984f1fe18f58c22d17858d489518c5b15c3fd879. |
| unverified-source | `0x343ba89125228f99f3f8afaf8d52e5add227627b` |  | 7 | 3 | 3 | 0% |  |
| unverified-source | `0x3c082ada03d40e3f8f81869f6189894f28d64dc6` |  | 7 | 3 | 1 | 14% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x7a7368891d5418b9798cc97e11c3c89c0310b6c6` |  | 6 | 1 | 5 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x057c92bd351f01573d6ca9dfe23035f1b7aa9147` | FrxSocialAccount | 6 | 5 | 1 | 100% |  |
| unverified-source | `0x4bc60e658b6faa56c98dd94116aefb1f49bb788a` |  | 6 | 2 | 1 | 0% |  |
| unverified-source | `0x53e3ba12677c461939ef60c94abe33d8a833da10` |  | 6 | 5 | 1 | 67% |  |
| unverified-source | `0x575456fa1004eb5c6331cdbbf9f0e5acce5d87be` |  | 6 | 6 | 1 | 100% |  |
| unverified-source | `0x3345268bf123f68163340a03f4ae6f8f52ab3a7d` |  | 6 | 6 | 1 | 100% | 6 of the 6 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 6 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x14f01bbaa1dcff8f12bfe1cd54b58a7ebe211b29` | BronAccount | 6 | 6 | 1 | 67% |  |
| forwards-incoming-eth | `0x32ecfd6b17e48b760714a76a4155cca1e82daf1a` |  | 6 | 3 | 1 | 17% | 2 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x7190aa3a9c0fd2c847b14dfa3f9109288fa76990. |
| unverified-source | `0x03f01026661a21b56c8f0ad8dd42372c5307af9a` |  | 6 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x80d95b9131883cbf4ec56ab7f2d96e23ae9a8b5c` |  | 6 | 6 | 1 | 100% |  |
| unverified-source | `0x7fdb426714ce53219054b9ae65924d9c6fc2de19` |  | 6 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x840c0aa3e04af730edb108482e44f21de09ceac9` | AdvancedEnjoyor2 | 5 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xda98669de7f4c4d5c2e41baf12574a67ecc25619` |  | 5 | 5 | 1 | 60% | 1 of the 5 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0x50055dc4c85b0c1f6ec8fe34b16aa059ec297896` | MASW | 5 | 5 | 1 | 100% | Verified on Blockscout but not found on Sourcify. |
| verified-forwarder | `0xd72bdc8db4b0a34d936b3e96b531a08937608162` | UniversalDelegationExecutor | 5 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x183cb0f9b078827fc94820ff55b103dd6f75ac53` |  | 5 | 3 | 1 | 0% | 3 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 3 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x3ae1f70cf6da80955936f5599d103fcf62162d10` | Reconstructed | 5 | 3 | 1 | 20% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. Dry run: 1 wei sent to 3 of 3 sampled accounts delegated here was passed straight on to 0x43b18f8fb488e30d524757d78da1438881d1aaaa. |
| unverified-source | `0x14eb85c766a24fa18a2008d9d2ba69344830e938` |  | 4 | 4 | 2 | 100% |  |
| verified-source | `0x9c34ac9479ea7b9f5df8525ff5ed98363057a87e` | Crime | 4 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xfb1b8fb55d1aabeb96bc1c36a9754b28e46a8b6a` |  | 4 | 4 | 2 | 100% |  |
| unverified-source | `0xafcb327f07999e7401d42162f3697c141418d1f3` |  | 4 | 4 | 1 | 0% |  |
| unverified-source | `0x3b7f030bb3b906e949452daf3259e632eed5ca97` |  | 4 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x6a97b1021d89fbd6bb8fcfff43a7428a22f0ebc8` |  | 4 | 4 | 1 | 100% |  |
| unverified-source | `0x87797a5f6dccc5fe87ea3f0da2f7c83c3e881024` |  | 4 | 2 | 1 | 0% |  |
| unverified-source | `0x3d6eba63af85c5e37aafadda16b7ddaa32f0b250` |  | 4 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x0000048a98ed27a0edc3f19cc52056b39b60419f` |  | 4 | 4 | 1 | 0% | 4 of the 4 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 4 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xbff64ed6f97e06fc1220105cedef7eccb0c5036a` |  | 4 | 4 | 1 | 0% |  |
| verified-source | `0x440eaad070ac7d4056c0c61157bfaa0ad51b4608` | EIP7702Contract | 4 | 3 | 1 | 0% | 1 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xa58588fbff536471a529833eb7fb818d7287844f` | ETWallet | 4 | 4 | 4 | 0% |  |
| unverified-source | `0x6b7b4294ad057157057b487b8a1034b673072e0c` |  | 4 | 4 | 4 | 0% |  |
| verified-source | `0x4aacf559e3e7ed62d1b73ac81b5f5109404aebd5` | AntidrainWeb | 3 | 1 | 1 | 0% | Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xcaf44ef11914715356ea4fbe9c22f6e9c19be70b` |  | 3 | 3 | 3 | 0% | 1 of the 3 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| verified-source | `0xb2fe786ec2584bac0217251cabc485e0b1116a9e` | AmbireAccount7702 | 3 | 3 | 3 | 0% |  |
| verified-source | `0x487db2fd20522c4a3ed542249483d9a12de66b1f` | Simple7702Account | 3 | 2 | 2 | 67% | Verified on Blockscout but not found on Sourcify. |
| forwards-incoming-eth | `0x7e6cf01e1879e4f7cd451269c4bb2f00afe0ace3` | Simple7702Account | 3 | 1 | 3 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x8dd5e6816ecbb59535f8c28f611cb3f8fb20216c. |
| unverified-source | `0x00000000228a69a77a83bba0d354505b8d17dc65` |  | 3 | 3 | 2 | 100% |  |
| verified-source | `0x157c9856e7b3c75375dd8bfcc7ee78546a25a37d` | BatchCallAndSponsor | 3 | 3 | 1 | 100% |  |
| verified-source | `0x000000004f43c49e93c970e84001853a70923b03` | Nexus | 3 | 3 | 1 | 100% |  |
| unverified-source | `0x0458e7e4d520353304cb149901738c8ed9bf6917` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x6eec2fb876c2f57ba7f9015a110b55364c36059a` |  | 3 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x768592e99b1a83d27b45f26fedd21453c6bd388a. |
| verified-source | `0x3427a6911210aac809e6d0bfeea6dea570c9bb58` | GaslessDelegate | 3 | 2 | 1 | 0% |  |
| unverified-source | `0x0a28ac031fa85561b30365207da8437692c2199e` |  | 3 | 3 | 3 | 0% |  |
| unverified-source | `0x715e7694c9789c06d25dd197a130cd42ebb2190b` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x3cf32d4d57e91e0a1c3658884040889dafbe5103` | RewardyDualEntryAccountV3 | 2 | 2 | 2 | 50% |  |
| verified-source | `0x438f67c2aa7ff150352295dcb190c19fb6672ad5` | AuthorizedExecutor | 2 | 2 | 1 | 50% |  |
| forwards-incoming-eth | `0x399fbfea9fce84e57976c5c57d6ce7725a7f96f4` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0xf37a277d125f8d5b690f2078dd97bbc9aac1ad4c. |
| verified-source | `0x613fb8bfed8711310a61a14f82f7fdbfb1e37c9e` | AlignedAccountProxy | 2 | 2 | 1 | 100% |  |
| unverified-source | `0x08bf3aa11cf3063ae49c9383e74eb72b3329aa24` |  | 2 | 2 | 2 | 0% |  |
| unverified-source | `0x649a7103d0df2cadb9082700040c8e4119015841` |  | 2 | 2 | 2 | 0% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x0a10c709c09a4037b788bc0d65ed0aca22ae1f7c` |  | 2 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0xb24043ebdc72ddc1923ec749cfbdfbeff3fc82f6` | HinkalWallet | 2 | 2 | 1 | 50% | Verified on Blockscout but not found on Sourcify. |
| verified-source | `0xe3014e9ab2739adef234b3829c79128746160178` | Tangem7702GaslessExecutorL1 | 2 | 2 | 1 | 50% |  |
| verified-source | `0xa644b40eb6991f888c4165a887c9c05421809431` | PeniwalletV12 | 2 | 2 | 2 | 0% |  |
| verified-source | `0x4986579bcdd269b3f3c51eb0954114b2694afcf4` | UDABatchExecutor | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xfefa71582aa46fe8de12895797fc3c5adea8fa5b` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0xd00e628a486a7d48471e918623332de5b98e0103` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0x149c4e69f0e20eb020ebd56c8506b0a7bd1d1158` |  | 2 | 2 | 1 | 100% |  |
| unverified-source | `0x87dc58542dbda22af93f122f289969b3cf7609b6` |  | 2 | 2 | 1 | 0% |  |
| unverified-source | `0x252fe07aff7bf7f39704a615b1b347827e90db7f` |  | 2 | 1 | 1 | 0% |  |
| unverified-source | `0xff77fd1e0a8b9f3812f43c84116f65c1d15d9db6` |  | 2 | 2 | 2 | 0% |  |
| unverified-source | `0x0cb57cacb3acd0340e355e55c4733dfe26f1935c` |  | 2 | 2 | 1 | 0% | 2 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 2 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| forwards-incoming-eth | `0x77f64403a328ffd675bc12e18bff559242a7f510` |  | 2 | 2 | 1 | 0% | Dry run: 1 wei sent to 2 of 2 sampled accounts delegated here was passed straight on to 0xa61919b4591110c344b3c7fb231dcb4e2df10e8a. |
| verified-source | `0x2f5e05a65f25d7bec3d8f02a9689cdf43eccd3e6` | MerchantConsolidator | 2 | 2 | 1 | 50% | 1 of the 2 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x9de14f18a862518684b899b8160ac8a0555072d8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe58f618f362ec751ea8220214419d4da3ffb644e` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0x079596b325d8d3b776ab304eb4b3ffe993a3abe9` | Contract | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). Verified on Blockscout but not found on Sourcify. |
| unverified-source | `0xd2bc5c2823856ae0fa5c79744cf09c3e9a9ff35b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x835861e0d3273048e182bd50022a27d463991984` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x7e7dd63e2d42993ce84060c594b52631fbb0505b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xd063a4286d77562b68693954a1113328867acc96` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3993dacd0ca1237820c3cccb9c112a86426c6430` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0xb544282ddc2906de7f610e54e08e4f568997017f` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x496481639b78087794f21c15454cfac8a169a14f` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xb872dade98af799e4d01efd03e73418c5bb2c111` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x4c262b0d2db9bf01009c6cab1a048b2e5c132862` |  | 1 | 1 | 1 | 0% |  |
| flagged-by-research | `0x557f37550196a3022aec6c2b1b4951900ea3e3c2` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x31a00175e7be8d8ba5453cfbf6c9be721069b32e. Marked as an EOA-targeted malicious delegate on Ethereum in the Huang et al. (USENIX Security 2026) artifact. |
| unverified-source | `0x5f4ce8a91be73b0b04b5509d25e83b1f5f67ad62` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x4cbb7b42900ffba0e69dc65ba94a300d1d583a81` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdbf7b773c75edf36553c05bc36e874d66d3fc520` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe04f583a1d3c4f9eab0e82304841d58c5b4a12df` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5b33248711b8e16547624381c6c6fdf962d0bd76` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x2b0f06f7717bb606d0c7cdf0df3960c980be0c52` |  | 1 | 1 | 1 | 0% |  |
| verified-source | `0xa46cc63ebf4bd77888aa327837d20b23a63a56b5` | Simple7702Account | 1 | 1 | 1 | 100% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x99ccad1d052ebeaa8bac127a1274c5a0ec03b58b` | BatchCallAndSponsor | 1 | 1 | 1 | 100% |  |
| verified-source | `0xdac17f958d2ee523a2206206994597c13d831ec7` | TetherToken | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x69d016bcdc926b3719d6e1c239e0d3a5fca43c20` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x6c48d8ae9107d3c91b71e09f57282505d19c4123. |
| unverified-source | `0xedf2e7414924ea46a67e0706a20481e197de9d29` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xc9267c05208308ddbe276ce4814737c70d9a6c40` |  | 1 | 1 | 1 | 100% |  |
| verified-source | `0x5884bff4876c979271e65d2fea8d0cf3bf6e6ccc` | Delegate | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x7d2c5d182473db296dafcaa2ffdb31c213f01f40` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xd1945bda1c461f68e0157e14c4f97ee3a6444f22` |  | 1 | 1 | 1 | 100% |  |
| forwards-incoming-eth | `0x45e87d68ff89dd2bc7729a86e776af9393ebf845` |  | 1 | 1 | 1 | 0% | Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x89fc1e38e17539e681b878eba80ba4500e12db26. |
| unverified-source | `0x1aee2707e8f3aea1ee3dce4263acfb7939b1fb6b` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x1e208fe5821d00262a5de733719c149bdc46dbc5` |  | 1 | 1 | 1 | 0% |  |
| forwards-incoming-eth | `0x42505b8dac31d70bd9d9006c7ffface81544dee6` | Forwarder | 1 | 1 | 1 | 0% | Its published source forwards incoming ETH in receive()/fallback(): ETH sent to an account delegated to it does not stay there. 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). Dry run: 1 wei sent to 1 of 1 sampled accounts delegated here was passed straight on to 0x94943b987a73fa0213f540d6efea887fc73bf6ea. |
| unverified-source | `0xf9d506044a49775f65eaecfe9b0fb434d1f3c20b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1ad04debacc16132e70eead3ba9cc6997f4f267e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf0275c7bf0d74ede0d7f669aec31c6d469ecd634` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb831c7c2fb3b08a226b7ed0837150fbf6ceea2f3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x81c99419e2e92aa294ab209f25858fd644a850e1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe636a4284a20c334377386acd55ca999f9c57ecb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x70d837f271e67df157c9f7746b4d0085f762feff` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd4a74a1872fd63f2fc4ce1fd1fa2d2a6f4ec74a0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3a300c43d67dd7225ff4988fb5ceb24b2127d04c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4e21454621fc47c76ba76c4c956e285456d590b1` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4ec16a6173c71809176335bee7786c6ecbf250bb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x88363185dc83dc0ca5fada4b03ead48cf105b52a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xd7e2f5e2e63da999e351e9dd423ffcc97cf10c65` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x3ee3526207e8fb25c4fe69e88363327948390349` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa10da90daa9271917fcb84b2690280d5b45fa9d4` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb6987b8548f847324f6392020cdeeee99e0b3ddd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x44b219ad3e772d091e085df026dfb068d00985a9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe3d87e55b5c49de49f95c1ed302be959c95dd78d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdab18405b58c10e6a19529b0101a1e099930af24` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x75879ce7d69cbfe04913254c32e3509bb2ca594e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x5e20e61dc210dbc3d1f93f2312d88e2e326100f3` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa1da3498c7bd0510804527b3c57d0207a8e552d8` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0de9d6f5cd2ec487011b49f22cb3baa1b78462dd` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb9e1c6d7f4dec19135096c22b04de2b4f389876b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x9513487513936b10cb38f949a201835ba954404e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe7693995ab7bb54013f4dfa5d9591d8f4b08e1fe` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x52bcd5d38ccd1dfbb5d2d58da6784281aec6ac5e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6d206309cacdc9def6519d837b25cc497c8d8213` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xb617450d5768612cf51e7254d6cb154e60a8d8ef` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1a2d9abf4bea4d9fb5cb279c969b5e5e97cd8850` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x1475a74b3255933a6fceb10bc0460339b03de41a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7ab5a5681a6481fd709fa1733690123cbaa9a347` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x7dd58bc5880e24ac03d8acf22cdb0a59dcd74e54` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x66b369e2e3ac50cd69a233d74b5352288c8d5424` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x17a91f639be7dbfbc4aff56d61852dd8f07da501` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x0fbdea4a0d4248ad4cd3d0c5f5e8404209aeb18e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x349666278c75995175fa0c73b9a1dd3a79172b5f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xba8a17f51736bdc884e4ab4a5e2872bae27f093b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xe560d5b9cdc41f97facaa6aae0467d27da515810` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x265589e041fac4fcb89b73680fff94d5cc618481` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbeb077a0d770fbd5b505bab25ce3cae961cccb07` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf95aa3a6dcdd9908bffbf397421485a48fd581d2` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xc9a30b66309c1f880ec5a01db7f3a188d2e1793e` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbbf7fedf0dba6247901c1e739cd58bf60b822bb0` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x911983bcfaff7c5265f2932210b352d10adf8e01` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x77b0361de907f22537f34efd6ad04951acee92da` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xac3284d6f5ee6104b6f34efe53f0fd8dd8f7ad1f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x078fde4258447132eda199f3d9d7dca77597433c` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xf2a6215106f0daeefa011a690865540e373be901` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6f8d170cd09a10c0eb6d9a53ae40bab703e5f4ed` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x4e4439379965f16f9918163ec20c6740b721a856` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x155f72876f9f85a3ac9d3e8ead0c0cd5eae9f9bd` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x13e00e089f81ad9f36b655c9e9a07c6bf1489a5a` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x81f604e86f6c02c982075efcea800de826598f2a` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x843469f223bad7ca390a8b6137c4f87955b97568` |  | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x78d29e8f7ab82abb2e9198b629d84244ea5088cb` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6e516bb803b157f5383defbdd2edb0ceaa872b2e` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0x8d22eed9e46907b587a4fbf86e8e1bb96c53f7ce` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| unverified-source | `0xa31bcc7f91d3d78ecbd8560c7c5dcd6cb9fd4e9b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xfe593c393bae5aa57c81a15c20810df99c40d70d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xee63f967af4cc36c3d54106ceb37d9a788cc5dc6` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xab3142d126dcca982f3b18fa3e0b4651789a4ebf` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbee567defb7ecd6c96a375b1f74cf2a894e7bff4` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0xbdec1ad2fc0f326b219bb3d45416a20214b12112` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). |
| unverified-source | `0x935e74d8a0d442c390b0142bd857c5ad49b95093` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xdc86dea6ee5a9d4df5b6f4ea8f469be4c1aebc3d` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x6c98ca96ce49c1ead6f061652d11e63eb2e6048b` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x484b88822783b9dc8fd9541652ef224ff8085741` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xa4625efd969f92755cdb818b3ab6cb026521ab2f` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0xbc7b2d2160c3e32633f87f8d71b7fee076cf30c9` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x936479b9b2d524714ec8b7d640b9e7ce5e5b1611` |  | 1 | 1 | 1 | 0% |  |
| unverified-source | `0x64ddcfb4fdd1c29ec002d5b7f723fe5fc8ff2d9f` |  | 1 | 1 | 1 | 0% | 1 of the 1 accounts that signed for this target also signed for a different target in this window (accounts being re-delegated back and forth). None of the 1 sampled signing accounts is delegated to this target right now (the authorization failed, was replaced, or was cleared). |
| verified-source | `0x114d1acf57133235acfb46d4d802c3edbedc36d0` | MaigaSmartAccount | 1 | 1 | 1 | 100% |  |
| unverified-source | `0x709b17036b0c5e6be29ffb82169833bac03ae2f2` |  | 1 | 1 | 1 | 0% |  |
