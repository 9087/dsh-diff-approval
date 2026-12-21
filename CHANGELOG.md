# Changelog

## [0.38.1](https://github.com/9087/dsh-diff-approval/compare/v0.38.0...v0.38.1) (2026-12-21)

### Bug Fixes

* **panel:** align the sidebar entry with the More row ([1b179a9](https://github.com/9087/dsh-diff-approval/commit/1b179a94cd71a844cbde1731dffbb6fc4cb9d62a))

## [0.38.0](https://github.com/9087/dsh-diff-approval/compare/v0.37.6...v0.38.0) (2026-12-13)

### Bug Fixes

* **compat:** pin installs and tell a release-runtime failure from a mount failure ([1f49854](https://github.com/9087/dsh-diff-approval/commit/1f4985427e29a56b3bbc6de80257570522c0592e))
* **panel:** open settings and keep menus stable on DSH 0.3 ([8a058e8](https://github.com/9087/dsh-diff-approval/commit/8a058e836e746590ca3a98789a4221b99e21d179))

## [0.37.6](https://github.com/9087/dsh-diff-approval/compare/v0.37.5...v0.37.6) (2026-12-01)

### Bug Fixes

* **compat:** boot newer DSH releases through their own connection apply ([7e0dc72](https://github.com/9087/dsh-diff-approval/commit/7e0dc72a04c60eabcc4e3e0b11254450a47d20da))
* **panel:** anchor menus at the press on old and new DSH shells ([fdc5d7f](https://github.com/9087/dsh-diff-approval/commit/fdc5d7fe5de16963f646e9d49e88d837a8299076))

## [0.37.5](https://github.com/9087/dsh-diff-approval/compare/v0.37.4...v0.37.5) (2026-11-12)

### Bug Fixes

* **preview:** render tables from CRLF files and empty table cells ([9b12034](https://github.com/9087/dsh-diff-approval/commit/9b12034533bef20677c2cba47759b4c58979b5ad))

## [0.37.4](https://github.com/9087/dsh-diff-approval/compare/v0.37.3...v0.37.4) (2026-11-05)

### Bug Fixes

* **deps:** stop shipping the host home-paths package ([12c87b6](https://github.com/9087/dsh-diff-approval/commit/12c87b684788e6810a9b430ff652b48dd2cdd9bc)), closes [#10](https://github.com/9087/dsh-diff-approval/issues/10)

## [0.37.3](https://github.com/9087/dsh-diff-approval/compare/v0.37.1...v0.37.3) (2026-11-05)

### Bug Fixes

* **diff:** keep blank lines inside a changed region ([2da8c52](https://github.com/9087/dsh-diff-approval/commit/2da8c52632e6ce8caa5f920fb114eabde028684f))
* **preview:** draw no code card in the empty column of a whole-file addition ([59706db](https://github.com/9087/dsh-diff-approval/commit/59706dbf50d85c3174f32c759a3b1ed2eee7654f))
* **preview:** keep matching table rows on one line in the double column ([40b26f4](https://github.com/9087/dsh-diff-approval/commit/40b26f48cbcca4a6b7858cab89a3262185f879d1))
* **preview:** widen the diff bar and rework the overview ruler ([2ecfc48](https://github.com/9087/dsh-diff-approval/commit/2ecfc482e0e2dd03d693c1b85e97785f6fb947a2))

## [0.37.2](https://github.com/9087/dsh-diff-approval/compare/v0.37.1...v0.37.2) (2026-11-05)

### Bug Fixes

* **diff:** keep blank lines inside a changed region ([2da8c52](https://github.com/9087/dsh-diff-approval/commit/2da8c52632e6ce8caa5f920fb114eabde028684f))
* **preview:** draw no code card in the empty column of a whole-file addition ([59706db](https://github.com/9087/dsh-diff-approval/commit/59706dbf50d85c3174f32c759a3b1ed2eee7654f))
* **preview:** keep matching table rows on one line in the double column ([40b26f4](https://github.com/9087/dsh-diff-approval/commit/40b26f48cbcca4a6b7858cab89a3262185f879d1))
* **preview:** widen the diff bar and rework the overview ruler ([2ecfc48](https://github.com/9087/dsh-diff-approval/commit/2ecfc482e0e2dd03d693c1b85e97785f6fb947a2))

## [0.37.1](https://github.com/9087/dsh-diff-approval/compare/v0.37.0...v0.37.1) (2026-11-01)

## [0.37.0](https://github.com/9087/dsh-diff-approval/compare/v0.36.1...v0.37.0) (2026-11-01)

### Features

* **panel:** deliver a comment as a titled trigger card in the chat ([c6edcac](https://github.com/9087/dsh-diff-approval/commit/c6edcac3d89968e1213ce61ce2c52435aefefd05))
* **panel:** one review-sidebar switch in the diff toolbar ([9fed49b](https://github.com/9087/dsh-diff-approval/commit/9fed49bdced7cec43b709f2eac0c3187e6ab2c6d))
* **panel:** structure-rendered Markdown diff behind a temporary switch ([9ad580c](https://github.com/9087/dsh-diff-approval/commit/9ad580c4c8cacef5cc28c263af861bc974d97b98))
* **preview:** code changes by line, and one continuous tint for merged blocks ([bb4912e](https://github.com/9087/dsh-diff-approval/commit/bb4912e7f83fcc224332a87f0a20b0e7af5f308c))
* **preview:** compare code fences by line only when the languages match ([6b9eed5](https://github.com/9087/dsh-diff-approval/commit/6b9eed595ddd6e939830ca6c4b9cc92880b28637))
* **preview:** hover focus by tint, not outline; square change blocks ([a661a7a](https://github.com/9087/dsh-diff-approval/commit/a661a7a31583057c8ba8bbeb73721a9b3ee0c57e))
* **preview:** one flow model for the single and double columns ([a82fa2c](https://github.com/9087/dsh-diff-approval/commit/a82fa2cda0c3527579c7becc36d448324c7007bb))
* **preview:** source twins, image cards and per-unit matching polish ([5d0b9b8](https://github.com/9087/dsh-diff-approval/commit/5d0b9b828268ba15dd2eb2c69dcd149917cb4189))
* **preview:** stack code and image pairs, and tint a whole differing-language fence in the double column ([32eb665](https://github.com/9087/dsh-diff-approval/commit/32eb66520e72a7616faac50c0d0c30296bb3d3ce))
* **preview:** tree-first diff built from syntax-tree inline children ([ad8fb8b](https://github.com/9087/dsh-diff-approval/commit/ad8fb8bb305f2ffc1e904d874dcb34b019a7e2ff))

### Bug Fixes

* **panel:** frame each side of the double column, and pair heading/rule twins side by side ([9b7849c](https://github.com/9087/dsh-diff-approval/commit/9b7849c8dc0ac9c08f6eb83772438681dcf262e0))
* **panel:** hold the reader's place across a preview keep or revert ([c24adc7](https://github.com/9087/dsh-diff-approval/commit/c24adc72a0c38b2c9036f14f34f581a1cd6a26ce))
* **panel:** mark swallowed table text where it is drawn, and snap sideways drift ([c142bd8](https://github.com/9087/dsh-diff-approval/commit/c142bd8be32407f1847a5641b322b5df18e34c02))
* **panel:** one frame for the two marker chips and for a code line pair ([6c8c786](https://github.com/9087/dsh-diff-approval/commit/6c8c7869516833302af3dc8eb950a2f38a06efae))
* **panel:** put the hover frame on the tint's own edge, one frame for merged blocks ([8d34260](https://github.com/9087/dsh-diff-approval/commit/8d342600e385c6067fc2cf1f794fddb90c5dcca8))
* **preview:** align the double column by the tree's own matches ([1671701](https://github.com/9087/dsh-diff-approval/commit/1671701e846c96b463713c1104aaf15a21d4f7c2))
* **preview:** draw code-line runs after the fence opening, not inside it ([c52399d](https://github.com/9087/dsh-diff-approval/commit/c52399da9e58cd46ab7403ce785d4f04579f0b71))
* **preview:** flash a jumped-to block only after its images settle ([e04c12b](https://github.com/9087/dsh-diff-approval/commit/e04c12b2c737e99cc6bfd28b788953503da60801))
* **preview:** keep sub-line blocks on whole lines, align matched list rows, draw inline type changes in place ([ad2ad84](https://github.com/9087/dsh-diff-approval/commit/ad2ad84f4e93aef22b547c79401fc3a85533363f))
* **preview:** re-inline images, pair loose lists, and skip empty word runs ([583eb1b](https://github.com/9087/dsh-diff-approval/commit/583eb1bf0bebc5db44ed63d2d96ca2a6673c82c5))
* **preview:** report an invisible change as one block per side, not one split block ([44fd5a4](https://github.com/9087/dsh-diff-approval/commit/44fd5a4abf2c861731d4ded4f657fb4957c96745))
* **preview:** stack heading/rule pairs tightly instead of side by side ([ad64bc9](https://github.com/9087/dsh-diff-approval/commit/ad64bc9ec20bced94bd56685ca14291109a531cb))

## [0.36.1](https://github.com/9087/dsh-diff-approval/compare/v0.36.0...v0.36.1) (2026-10-19)

### Bug Fixes

* **panel:** draw the source from its top when the preview closes on a settled file ([d2c7cc5](https://github.com/9087/dsh-diff-approval/commit/d2c7cc586de3ec786d786c6244f42018da90ca23))
* **panel:** measure a Shift range from the row the pick began at ([559a6b6](https://github.com/9087/dsh-diff-approval/commit/559a6b63bdfcab6e50fa3fbddd5b9ba51b587a77))

## [0.36.0](https://github.com/9087/dsh-diff-approval/compare/v0.35.0...v0.36.0) (2026-10-18)

### Features

* **panel:** keep the go-to button in place and disable it in the Markdown preview ([afa77e6](https://github.com/9087/dsh-diff-approval/commit/afa77e66cb29b674a8a334b924f8972e7c642631))

### Bug Fixes

* **panel:** keep the card reservation up with the writing field without forgetting a refused pass ([edf93cf](https://github.com/9087/dsh-diff-approval/commit/edf93cf18564263a7ffae07ccf3b708682b65c95))
* **panel:** measure the scrollbar for the ruler, and air the thumb by a pixel ([342e1eb](https://github.com/9087/dsh-diff-approval/commit/342e1eb902fd4971bc05b7d8fb12047fde418afc))

## [0.35.0](https://github.com/9087/dsh-diff-approval/compare/v0.34.0...v0.35.0) (2026-10-15)

### Features

* **panel:** copy the full path from the file menu, not the spelling it was raised on ([7b68b83](https://github.com/9087/dsh-diff-approval/commit/7b68b837e26990df94f3b15463d9c670e060afb5))

### Bug Fixes

* **panel:** give a file with no readable text its own state, not a no-diff answer ([4046c68](https://github.com/9087/dsh-diff-approval/commit/4046c689d957e525f2eb90c1b787db6b4ded66f4))
* **panel:** let the writing field grow with its content again ([ea61ced](https://github.com/9087/dsh-diff-approval/commit/ea61ceda21c84148e1a22fc740757d7469739ef6)), references [#185](https://github.com/9087/dsh-diff-approval/issues/185)
* **panel:** stop the search match from dragging the view back after a keep ([05c4dcf](https://github.com/9087/dsh-diff-approval/commit/05c4dcf04cfd58cd52408da52a6bb43070c91d6a))

## [0.34.0](https://github.com/9087/dsh-diff-approval/compare/v0.33.0...v0.34.0) (2026-10-11)

### Features

* **comments:** write a card when it is placed, so an unsent one is listed ([7daa609](https://github.com/9087/dsh-diff-approval/commit/7daa609cce4dd22e259ccf9be0cf8ca986cdfa9a))
* **host:** annotate a file outside the workspace ([cc63f4d](https://github.com/9087/dsh-diff-approval/commit/cc63f4d355a50fc7238d14349b2627e92770efc7))
* **panel:** step back through the reader's own jumps with the mouse's side button ([396abba](https://github.com/9087/dsh-diff-approval/commit/396abbac8708f0e971905f14bbd4745b0f5f69dc))
* **panel:** the comment field wraps, grows, and keeps Shift+Enter for a newline ([983f2fb](https://github.com/9087/dsh-diff-approval/commit/983f2fbf447adff28c9591e821063c626f8158a3))

### Bug Fixes

* **client:** keep both columns' line order in the side-by-side view ([beef11f](https://github.com/9087/dsh-diff-approval/commit/beef11f835148f9cfa4704ab75584e3c54fa6618))
* **panel:** keep a comment card's height and the view's scroll out of their own feedback ([d4f8003](https://github.com/9087/dsh-diff-approval/commit/d4f8003a1a379b23022adcece5b29f6cd18dc91a))
* **panel:** keep a thread replying until its turn ends, and refuse writing while it does ([67d29d6](https://github.com/9087/dsh-diff-approval/commit/67d29d62f3ead7247931be6d743fa1990a5ade7b))
* **panel:** keep the side-button listener on the panel that is showing, and pin the step back ([32d30f1](https://github.com/9087/dsh-diff-approval/commit/32d30f13d1e5c62562f725c02deef7f532557e05))

## [0.33.0](https://github.com/9087/dsh-diff-approval/compare/v0.32.0...v0.33.0) (2026-10-08)

### Features

* **panel:** centre the match a search jump lands on ([cb1f0b2](https://github.com/9087/dsh-diff-approval/commit/cb1f0b20a3f08f95865ece75cb8b5223473fba9f))

### Bug Fixes

* **client:** admit a file press only when the shell marks it as one ([b7d1429](https://github.com/9087/dsh-diff-approval/commit/b7d142918a43d646b39ad89d268a7fb33b935283))

## [0.32.0](https://github.com/9087/dsh-diff-approval/compare/v0.31.0...v0.32.0) (2026-10-07)

### Features

* **panel:** act on the lines a selection names ([44f0866](https://github.com/9087/dsh-diff-approval/commit/44f0866f41e7b7698138fd58674bb5e95a689eb7))

### Bug Fixes

* **panel:** settle an entry whose change was committed ([e7ce281](https://github.com/9087/dsh-diff-approval/commit/e7ce2818dff5ae5d2f61147d7fab48d89ebb8867))

## [0.31.0](https://github.com/9087/dsh-diff-approval/compare/v0.30.1...v0.31.0) (2026-10-07)

### Features

* **comments:** key a lineage's comments and undo stacks to its root ([e2fe32b](https://github.com/9087/dsh-diff-approval/commit/e2fe32b05e197b305d928e35c52e4904955ca156))
* **panel:** carry shortcuts in the shell's own keycaps ([ee07b3e](https://github.com/9087/dsh-diff-approval/commit/ee07b3e120378286d63b548a104ca090de57612d))
* **panel:** explain the file menu, and let the reader switch it off ([47987bc](https://github.com/9087/dsh-diff-approval/commit/47987bc54d42ce04721f40e3b6c108666428c396))
* **panel:** mark a comment's class with a coloured dot, and stop a restart from eating annotations ([23c1d22](https://github.com/9087/dsh-diff-approval/commit/23c1d22db20ceb826f66e4d6aaadc9e63e07bb62))
* **panel:** mark the row a session shares with its child too ([f1e4a02](https://github.com/9087/dsh-diff-approval/commit/f1e4a0259fe2cd84c9312d6da93cd7e5d6ae0eaa))
* **panel:** name the session a row came from, and require its workspace ([0bad7d8](https://github.com/9087/dsh-diff-approval/commit/0bad7d8d474ba95b4c8389c80c52741b5f6c1fcb))
* **panel:** offer copying the file path from the chip menu ([f84671c](https://github.com/9087/dsh-diff-approval/commit/f84671c89b56f463ddcbece5d5b44903895e66e1))
* **panel:** open the file a Markdown link names, without navigating away ([25fdf92](https://github.com/9087/dsh-diff-approval/commit/25fdf9206c36a3f202b04049edf7ade6e034f7dc)), references [#fragment](https://github.com/9087/dsh-diff-approval/issues/fragment)
* **panel:** open the review menu from any file press, and keep the count cheap ([2401b28](https://github.com/9087/dsh-diff-approval/commit/2401b284d5c81136c7ceacde960c50daf4b72f01)), references [#fragment](https://github.com/9087/dsh-diff-approval/issues/fragment)
* **panel:** show what the sessions in this lineage changed ([bbf2d92](https://github.com/9087/dsh-diff-approval/commit/bbf2d92edc6cbadf3064b2ba027ed2656b26bbf0))
* **panel:** tell the reader when a newer release of this plugin is out ([d34687e](https://github.com/9087/dsh-diff-approval/commit/d34687e1c52cb945d8d53f1cfa0b1f4187a9af2e))
* **pending:** mark a change the reader has not looked at ([dd4bbeb](https://github.com/9087/dsh-diff-approval/commit/dd4bbeb89b52ec2bdfe46264250893febb0bef81))
* **settings:** default the CJK code font and comment mode on, and title every dialog ([d6f282f](https://github.com/9087/dsh-diff-approval/commit/d6f282fc1c1a23b01ab7a919d018d4c772a741dd))
* **settings:** park each settings group header at the top of the scroll area ([e031456](https://github.com/9087/dsh-diff-approval/commit/e03145614f338cae1f14a804ce9be65b23c40be8))

### Bug Fixes

* **actions:** the pressing seat governs the write, and its pair remembers it ([ca20adf](https://github.com/9087/dsh-diff-approval/commit/ca20adfffbe04dc66b59b167943e64a13da8e5da))
* **client:** answer the newest list when no session is named ([9c210f3](https://github.com/9087/dsh-diff-approval/commit/9c210f371bd3c63e735d93a3d899e4553d6761b6))
* **panel:** address a chip menu's press to the session it came from ([929976e](https://github.com/9087/dsh-diff-approval/commit/929976ebb6dfeb85983acb0f116557dbdbb7b7d8))
* **panel:** draw a reader's first reply on a card the agent placed ([8ecf371](https://github.com/9087/dsh-diff-approval/commit/8ecf3714318949ee933d08f3e7993ddf6ebe1acf))
* **panel:** give the line-number column the panel's own surface ([a43ffe2](https://github.com/9087/dsh-diff-approval/commit/a43ffe208af2f9020ea61a9ef7b9d842863c0322))
* **panel:** hold the tree's scroll strip open like the two lists ([a286e80](https://github.com/9087/dsh-diff-approval/commit/a286e80b7764f710a98a07841260424d24edb295))
* **panel:** keep a comment's dot honest across two answers ([a37a226](https://github.com/9087/dsh-diff-approval/commit/a37a226558d63a10f76a5031d86307cb70123e1f))
* **panel:** keep the bulk actions to the rows they can act on ([e2632f6](https://github.com/9087/dsh-diff-approval/commit/e2632f6d911c9f7e033c5b208306d4a5fc34348a))
* **panel:** keep the bulk footer's buttons and words fixed ([b011d21](https://github.com/9087/dsh-diff-approval/commit/b011d21a4097f9bd67a007cdeeb4abee5c185d84))
* **panel:** name the answer "don't remove", and scope its quiet to the session ([bdb0185](https://github.com/9087/dsh-diff-approval/commit/bdb0185170d0dff16e748a40266d18e8ac4a1180))
* **panel:** read one session's list, and stop the dot from flashing ([0b5fdb5](https://github.com/9087/dsh-diff-approval/commit/0b5fdb5ad15f17e78df7cd47c2a21334c5fca444))
* **panel:** say and show exactly what a bulk press will do ([c838139](https://github.com/9087/dsh-diff-approval/commit/c838139fa00e20e9388b315c9f6e9639ebba66d3))
* **panel:** settle every bulk action out of the list ([dcbcc6e](https://github.com/9087/dsh-diff-approval/commit/dcbcc6e607f999b3e23e3d5d57ad2f58786b6b43))
* **panel:** show nothing while there is no session to review ([6c0224c](https://github.com/9087/dsh-diff-approval/commit/6c0224c690fb8b299e35847867dd75e170f79ccc))
* **panel:** stop reserving room for a right sidebar the shell has collapsed ([9058660](https://github.com/9087/dsh-diff-approval/commit/9058660ff89e65f1b31276cf068733fcde4990a7))
* **panel:** stop the panel's list text from being selectable ([b10620f](https://github.com/9087/dsh-diff-approval/commit/b10620fad057a1dc9ad0b9833b0de2338b6c468e))
* **panel:** tell the truth about what a row's whole-file action will do ([65c4608](https://github.com/9087/dsh-diff-approval/commit/65c4608d0ac3f3379dc134211317588c0c9e7387))

### Performance Improvements

* **panel:** keep the count out of the full list read ([f30eb89](https://github.com/9087/dsh-diff-approval/commit/f30eb8976e6512edd7e83e8329d903704889dc09))

## [0.30.1](https://github.com/9087/dsh-diff-approval/compare/v0.30.0...v0.30.1) (2026-09-28)

## [0.30.0](https://github.com/9087/dsh-diff-approval/compare/v0.29.1...v0.30.0) (2026-09-28)

### Features

* **annotate:** let the agent annotate code with the review panel's cards ([1bf3008](https://github.com/9087/dsh-diff-approval/commit/1bf30084b8aa93f9a00575e7aa7927be91f3c749))
* **chip:** branch a produced-file chip press into the review menu ([1e78323](https://github.com/9087/dsh-diff-approval/commit/1e78323c00631f8d968b2815388b85b71e85c209))
* **comments:** pick comments in the list, and close the pick in one host call ([554d985](https://github.com/9087/dsh-diff-approval/commit/554d9855a35f4e6a155a4280dd88cbb4ae8ffea8))
* **comments:** store a comment on the host and read its answer from its turn ([049f78e](https://github.com/9087/dsh-diff-approval/commit/049f78e93b2d01c7fb2c1c10db1263877f1577ee))
* **comments:** undo and redo a comment card, and keep the cards a removal takes ([dbfeb4c](https://github.com/9087/dsh-diff-approval/commit/dbfeb4ccb2b5157b28a7291f5576e4c5bf6f57b3))
* **panel:** draw the host's comments, and land the box a jump named ([5531acb](https://github.com/9087/dsh-diff-approval/commit/5531acb4b8db54a0a4b2508e830dda3d142462f9))
* **panel:** say version control in the VCS actions' copy ([2dd2940](https://github.com/9087/dsh-diff-approval/commit/2dd294037bc46421340c7db29b8318ac2ed2cc1d))
* **pick:** pick files in the list, and ask before every bulk action ([bb7981e](https://github.com/9087/dsh-diff-approval/commit/bb7981e6c7fa1bb165170a9ca7953ebf38373d69))
* **pick:** pick on the press, and keep the list out of the menu's way ([9f842f1](https://github.com/9087/dsh-diff-approval/commit/9f842f156a25c1dee1d818db237579dee8fee637))
* **pick:** settle a pick of files in one host call ([1515c57](https://github.com/9087/dsh-diff-approval/commit/1515c57031defcc755ea8d962b875ece984658b2))

### Bug Fixes

* **client:** mint a comment's id without a secure context, so a tablet can write one ([5cde958](https://github.com/9087/dsh-diff-approval/commit/5cde958bda87ef4d30e3b525e6b02a7e099bedfe))
* **client:** route every press the shell answers with its own file preview ([8258d12](https://github.com/9087/dsh-diff-approval/commit/8258d122faca35938cbe092e8f947a2027a0d6d3))
* **client:** survive the 0.1.7 shell, which renamed every icon and moved the session ([e762acb](https://github.com/9087/dsh-diff-approval/commit/e762acb9f3dc602da885c2e11ecd74b3140e2af5)), references [#130](https://github.com/9087/dsh-diff-approval/issues/130)
* **comments:** say which file a removal-only comment's numbers came from ([5457985](https://github.com/9087/dsh-diff-approval/commit/54579851fb05f0ccc18ca2f6dd126f516e5194c0))
* **comments:** the band is the frame the reader drew, and the question carries it ([6cd6c23](https://github.com/9087/dsh-diff-approval/commit/6cd6c23690e58eebec1f9338e80c2d57a951b745))
* **panel:** answer the removal ask with a button, and stop over-claiming ([dcbc485](https://github.com/9087/dsh-diff-approval/commit/dcbc48559f5ffd1fe8cebfa256fc8a09780e38cb))
* **panel:** ask before a removal takes comments, and let a docked panel undo ([a4a56f7](https://github.com/9087/dsh-diff-approval/commit/a4a56f788f1d38f21f70cb1607fb5f07c631a2fb))
* **panel:** draw an agent's card as the agent's turn, and list comments by arrival ([cc00dfe](https://github.com/9087/dsh-diff-approval/commit/cc00dfeee4988b4cb5bc0c4893883f2e90ccdc0c))
* **panel:** keep a jump trying until it lands, not just on one measurement ([901322a](https://github.com/9087/dsh-diff-approval/commit/901322a68b12d06d9cf900a865331c45de34f10b))
* **panel:** keep a landing true while the heights it was computed from settle ([6b238b3](https://github.com/9087/dsh-diff-approval/commit/6b238b348430e2c46edf09035be2d17d857091eb))
* **panel:** land a jump again once the pane can hold where it points ([bbbd69c](https://github.com/9087/dsh-diff-approval/commit/bbbd69c541c12a427764c29738d983b15dbfa83a))
* **panel:** mark a comment outdated once its own line has been deleted ([6723d59](https://github.com/9087/dsh-diff-approval/commit/6723d59d0ea9bb5b2828a6ed3a847cf47253f307))
* **panel:** pin the thread header's menu and ellipsise a long path from the front ([d0190ca](https://github.com/9087/dsh-diff-approval/commit/d0190ca4e6e2e7df974c45d56111b54fd2246182))
* **panel:** tell the panel's own scroll from the reader's, so a landing can correct itself ([2403cad](https://github.com/9087/dsh-diff-approval/commit/2403cadf7bf69f17c3e75132eabfaabb41c41fb3))
* **pick:** make 回退并移出 drop the row, and warn when a removal takes comments ([7252ac4](https://github.com/9087/dsh-diff-approval/commit/7252ac4a2e4ddae219cdb593f4944f17dcd2c29e))
* **state:** retry an atomic write whose rename a held handle refused ([de8c287](https://github.com/9087/dsh-diff-approval/commit/de8c28772b29a98e4086009858e839cdc7b5ee4f))
* **vcs:** read the git import against the last commit, not the index ([c5c2a31](https://github.com/9087/dsh-diff-approval/commit/c5c2a3175373a2119efd48a25dca0e384c0fdf04))
* **vcs:** resolve both sides before deciding a change is in scope ([5a8534d](https://github.com/9087/dsh-diff-approval/commit/5a8534dc1f3b447904b7d3d8cadb07bae90df8d8))
* **vcs:** run version-control commands on 0.1.7's shell seam too ([ba60f54](https://github.com/9087/dsh-diff-approval/commit/ba60f549e99168d9bfdc6521a5f4e9859053b434))

## [0.29.1](https://github.com/9087/dsh-diff-approval/compare/v0.29.0...v0.29.1) (2026-09-22)

### Bug Fixes

* **font:** put the code column on the font through the class the panel renders ([09779ac](https://github.com/9087/dsh-diff-approval/commit/09779ac2a9e9c9143d213b03e6338459bf2443ae))
* **font:** serve the manifest the client asks for, and say when the slices are missing ([2ce2506](https://github.com/9087/dsh-diff-approval/commit/2ce250611af9628f6323dfb3e46b623797d94d4b))

## [0.29.0](https://github.com/9087/dsh-diff-approval/compare/v0.28.0...v0.29.0) (2026-09-22)

### Features

* **font:** bundle a 2:1 CJK code font, off until asked for ([90981cc](https://github.com/9087/dsh-diff-approval/commit/90981cc350a42471cbe4d451c22ddc3fb76e8fe9))
* **panel:** name both ways to keep and to put back in a row's menu ([ebefe5a](https://github.com/9087/dsh-diff-approval/commit/ebefe5aa6e0d5a16a99a79f2ee0870e7c2502851))

### Bug Fixes

* **comments:** list only the inline syntax a comment can render ([804f5a9](https://github.com/9087/dsh-diff-approval/commit/804f5a9480855141139d9d709962ad1ca855b0e1))
* **panel:** say why a typed path could not be opened ([09ebfbc](https://github.com/9087/dsh-diff-approval/commit/09ebfbc458a7f610ecdf30b46ffe3c94b15037f4))

## [0.28.0](https://github.com/9087/dsh-diff-approval/compare/v0.27.0...v0.28.0) (2026-09-21)

### Features

* **client:** add the diff ruler to the side-by-side view ([8551800](https://github.com/9087/dsh-diff-approval/commit/8551800d4d02138abfb144a582b9615489a791c3))
* **client:** centre the go-to popup and give it the search bar's look ([cc4f647](https://github.com/9087/dsh-diff-approval/commit/cc4f647435a50c1e3f502214cae3e5f31fbcde69))
* **client:** drop a file's comments when it leaves the list ([d332564](https://github.com/9087/dsh-diff-approval/commit/d33256413960fda669314c5304c4fe707f62e73d))
* **client:** group the comments tab's comments by file ([5f8ad7d](https://github.com/9087/dsh-diff-approval/commit/5f8ad7d286d6ef4e0ead21971800b596cfca5089))
* **client:** list a comment on one line, named by its lines ([4351dd1](https://github.com/9087/dsh-diff-approval/commit/4351dd1a955537056eee7eaa630c67279d3d5655))
* **client:** name a comment group's file in full on hover ([ebd42d3](https://github.com/9087/dsh-diff-approval/commit/ebd42d3554cea7d3c9df920ec69ba972ad086543))
* **client:** name an unwritten comment by its box's placeholder ([a5bbf6e](https://github.com/9087/dsh-diff-approval/commit/a5bbf6eb7c9c70486094e667b128d7291049ef4e))
* **client:** scroll both panes together when a strip is dragged with Ctrl held ([c7ea9fc](https://github.com/9087/dsh-diff-approval/commit/c7ea9fc4be4b798c0b232c9218e28921db7c29fd))

### Bug Fixes

* **client:** measure a comment block's content, not its own reservation ([7e28ef9](https://github.com/9087/dsh-diff-approval/commit/7e28ef93a1e62b52cc0b65cd02a93c9b562749d5))
* **client:** publish a turn's end through the session stores ([06f5a1b](https://github.com/9087/dsh-diff-approval/commit/06f5a1bccc48f05e7c2f60a1322d58f8e034da1b))
* **client:** say once when the pending state cannot be written to disk ([de9290a](https://github.com/9087/dsh-diff-approval/commit/de9290a9bec25920f29fca473bc087c4ce21b3dc))
* **client:** wrap to the first change after the last block is handled ([ca85c49](https://github.com/9087/dsh-diff-approval/commit/ca85c49a36cedb5e2c8557024d51a6ef299e0de4))
* **host:** carry the persist failure on the list value, so the panel can report it ([a5cb420](https://github.com/9087/dsh-diff-approval/commit/a5cb420e2ea6c0f607982aff8eda6a54298deeeb))

## [0.27.0](https://github.com/9087/dsh-diff-approval/compare/v0.26.0...v0.27.0) (2026-09-20)

### Features

* **comment:** say the answer is still coming while it streams ([92ba2eb](https://github.com/9087/dsh-diff-approval/commit/92ba2ebb728159be12ae28a11e77dc795d0e5296))
* **panel:** comment on a selection in the side-by-side view ([8159a7d](https://github.com/9087/dsh-diff-approval/commit/8159a7d28363a727a90e52a284d6e443fcc7f88f))
* **panel:** count the comments on the tab, and space the number off the label ([953fa8f](https://github.com/9087/dsh-diff-approval/commit/953fa8fc785c42bbb3b066d50b3f14be95967f16))
* **panel:** end a comment from the list, and let a file go quiet ([ebd122c](https://github.com/9087/dsh-diff-approval/commit/ebd122c3f2556526d208c485849835ab4d5236b2))
* **panel:** go to a line of the file, by chord or by button ([d8d371d](https://github.com/9087/dsh-diff-approval/commit/d8d371d77bd9ea7fbff89e494d64df9801665be3))
* **panel:** keep the list wide enough for its footer on one line ([74004b9](https://github.com/9087/dsh-diff-approval/commit/74004b986fb7f1f6313abe2b7ac0fa96d06bc85d))
* **panel:** quote and jump to a comment in the side-by-side view ([63b3a7c](https://github.com/9087/dsh-diff-approval/commit/63b3a7c360981e6c5c463a59db20a11d82733f20))

### Bug Fixes

* **comment:** reserve an outdated quote in the rows it draws ([63df2dd](https://github.com/9087/dsh-diff-approval/commit/63df2ddda1bea0c26b595edd782f65da28b1d147))
* **host:** create the storage directory on Windows, so pending changes persist ([d154f30](https://github.com/9087/dsh-diff-approval/commit/d154f30480256a75d44d2c32c98726175e347f23)), references [#6](https://github.com/9087/dsh-diff-approval/issues/6)
* **host:** report a failed persist at error level, once per message ([654daa1](https://github.com/9087/dsh-diff-approval/commit/654daa1984434a2c5fb4c9309bfaf73e8ce80f10))
* **panel:** drive a side-by-side selection inside the column it began in ([47758cd](https://github.com/9087/dsh-diff-approval/commit/47758cdaf9dac19d4af8094be1dfa4ba2b266450))
* **panel:** end the selection when the press lands on its own row ([eda82f4](https://github.com/9087/dsh-diff-approval/commit/eda82f4bd1beab8a9deafae426c7e6d26d4f21aa))
* **panel:** give the sidebar guide entry the mark the header button wears ([a5c11c9](https://github.com/9087/dsh-diff-approval/commit/a5c11c9ef1dd2b71e38bd8778c2764f84a3b35b3))
* **panel:** judge a thread outdated by the code the file still has ([bd535ba](https://github.com/9087/dsh-diff-approval/commit/bd535ba5d834d907c34656e396796c25e891badd))
* **panel:** keep a side-by-side thread's plate opaque and scrolling with the code ([4a78873](https://github.com/9087/dsh-diff-approval/commit/4a788734b4dda7dfb51354d096d688be7fb63592))
* **panel:** keep the reader's place when the pane remounts under them ([39cf53b](https://github.com/9087/dsh-diff-approval/commit/39cf53b18cc8beedb26ca362c2976922108f6af6))
* **panel:** run the divider between the halves to the bottom of the view ([5aa8b66](https://github.com/9087/dsh-diff-approval/commit/5aa8b666922260df2f07dcd27d4f51abf65bee77))
* **panel:** say what the remove prompt's box lasts for ([b511b1d](https://github.com/9087/dsh-diff-approval/commit/b511b1d8ee21e3bcb335fc2f03a64b8c1740f3ec))
* **panel:** wash both halves of a commented pair ([371e6d0](https://github.com/9087/dsh-diff-approval/commit/371e6d0e72d5415f6cfe5b87eafc2108695a5f3d))

## [0.26.0](https://github.com/9087/dsh-diff-approval/compare/v0.25.0...v0.26.0) (2026-09-18)

### Features

* **host:** open a named path by reading it, with no VCS scan ([6019c41](https://github.com/9087/dsh-diff-approval/commit/6019c418f66bf287336233028ebf4cf04b17c085))
* **panel:** end a text selection on a press at the panel's chrome, not its content ([d2e15ca](https://github.com/9087/dsh-diff-approval/commit/d2e15cac8d0f0cdeda042764a678d29d07610471))
* **panel:** give the block its own frame, and grey an outdated comment out ([c9849ac](https://github.com/9087/dsh-diff-approval/commit/c9849acb3d47b171251dd526e8ccf61e30a00d85))
* **panel:** list every comment the open files carry, and land a jump on one ([0bf6b51](https://github.com/9087/dsh-diff-approval/commit/0bf6b5135926ec552fbf18082650dc2a430fd48b))
* **panel:** open a named path at once, ask one question at a time, and cut the drag cost ([01429fd](https://github.com/9087/dsh-diff-approval/commit/01429fde242c7ca64adab86069f76a23f91ce7a4))
* **panel:** set a comment in the chat's own type, and measure its chips as boxes ([2bee621](https://github.com/9087/dsh-diff-approval/commit/2bee621c2153134a7e1fed6c4734a14d67815c5c))
* **settings:** call the lead-rows setting a jump setting, comments included ([a37170f](https://github.com/9087/dsh-diff-approval/commit/a37170f93e793b5963e3f47e7563e3cf0c6ac15a))

### Bug Fixes

* **panel:** give the writing field and its button the toolbar's own height ([d647cc6](https://github.com/9087/dsh-diff-approval/commit/d647cc605e2751610c8b4be88baf14f6b4c8ab90))
* **panel:** re-anchor a comment by its own rows, in one pass ([1543972](https://github.com/9087/dsh-diff-approval/commit/15439725afead8ce0d05ebca70fa14f9d69d2514))

## [0.25.0](https://github.com/9087/dsh-diff-approval/compare/v0.24.1...v0.25.0) (2026-09-18)

### Features

* **host:** add one exact file by name, and report the entry it landed as ([13d7f77](https://github.com/9087/dsh-diff-approval/commit/13d7f7744233f80eabcbb8f55c08e374311bf455))
* **panel:** act on a list row from its own right-click menu ([2336644](https://github.com/9087/dsh-diff-approval/commit/2336644993804847854bd1a7daa9eb04d91d12f8))
* **panel:** keep the code's own scroll from rubber-banding ([68315e7](https://github.com/9087/dsh-diff-approval/commit/68315e715d107025e9b42a987bcb08acfdf18371))
* **panel:** offer 移出 instead of keep/revert for a file with no diff left ([ce608e1](https://github.com/9087/dsh-diff-approval/commit/ce608e1d18c9b1e4a63d05e724a97d8cbabc1990))
* **panel:** open a path typed into the header's path line ([3fa4e1a](https://github.com/9087/dsh-diff-approval/commit/3fa4e1ae656d3217b772924cc7ee68923cc7e232))
* **panel:** rework comment threads, their quote and the code's line numbers ([2af5e94](https://github.com/9087/dsh-diff-approval/commit/2af5e9484cf43448ed59094f0e84e7f8b87ca3de))
* **settings:** move the auto-paste switch to the comments group ([d29a1df](https://github.com/9087/dsh-diff-approval/commit/d29a1df8c3203d1601cd20e4be3bfe1b281f423d))

## [0.24.1](https://github.com/9087/dsh-diff-approval/compare/v0.24.0...v0.24.1) (2026-09-15)

### Bug Fixes

* **panel:** keep the list's rows a fixed 8px from the card's edge ([0b0101a](https://github.com/9087/dsh-diff-approval/commit/0b0101ab81e3d686976eb9ac93d121776e2bd8f5))

## [0.24.0](https://github.com/9087/dsh-diff-approval/compare/v0.23.2...v0.24.0) (2026-09-15)

### Features

* **panel:** fill in a waiting comment's ellipsis one dot at a time ([cd498d6](https://github.com/9087/dsh-diff-approval/commit/cd498d60efc1898031e61ef951942097925a1b97))
* **panel:** hold back the browser's selection menu over the panel ([f5d2c5f](https://github.com/9087/dsh-diff-approval/commit/f5d2c5f8247040caecc6659124beae2c885db01e))
* **panel:** keep comment threads for the life of the page ([96f0391](https://github.com/9087/dsh-diff-approval/commit/96f039192d8fbee81de67dcf31409e78a906ba58))
* **panel:** let the panel's content be selected, and nothing else ([4567fcf](https://github.com/9087/dsh-diff-approval/commit/4567fcf08d6d38f86818a33ba09a78921031f886))
* **panel:** mark a comment outdated when the code it named is gone ([8514954](https://github.com/9087/dsh-diff-approval/commit/8514954c3ccbe55db072ba019cc1e8086139277c))

### Bug Fixes

* **panel:** line the file list's card and row up ([7334696](https://github.com/9087/dsh-diff-approval/commit/7334696e2d5a47ee0dd6d9b0c3d158ee7bd2931f))
* **panel:** name keep and revert in Chinese in the settings description ([f646a3b](https://github.com/9087/dsh-diff-approval/commit/f646a3b1f1b924f19859fdab19623af14d211545))
* **panel:** print the comment chord on the button instead of a tooltip ([98db61c](https://github.com/9087/dsh-diff-approval/commit/98db61c0083274ef7e5840bd1b779983673136df))
* **panel:** put a comment back where its code was when its range is gone ([e2aeca8](https://github.com/9087/dsh-diff-approval/commit/e2aeca8d69bc871516898ac9795ce029aeae4a5b))
* **panel:** show the list when it is folded for good ([82e3374](https://github.com/9087/dsh-diff-approval/commit/82e3374765d45a8e8cad7c2edceed7dc5c5d3502))
* **panel:** stop saying a comment is queued once the session takes it ([aa55f8c](https://github.com/9087/dsh-diff-approval/commit/aa55f8c593a1af0a5e7713a77d83a982172e2d71))

## [0.23.2](https://github.com/9087/dsh-diff-approval/compare/v0.23.1...v0.23.2) (2026-09-15)

### Bug Fixes

* **panel:** paint the comment thread's surface on its row, not on the block ([2c0921e](https://github.com/9087/dsh-diff-approval/commit/2c0921e9cf0ea6a30ed8333f2c1b39557bb0439a))

## [0.23.1](https://github.com/9087/dsh-diff-approval/compare/v0.23.0...v0.23.1) (2026-09-14)

### Bug Fixes

* **panel:** carry a long turn whole instead of clipping it mid-paragraph ([acf1332](https://github.com/9087/dsh-diff-approval/commit/acf1332f7e596675fcf76bc9ef88529304f10f82))
* **panel:** re-measure the code box when the view mode changes ([87c659b](https://github.com/9087/dsh-diff-approval/commit/87c659b448af4b617e4f91a129e7d29ee145ec5e))

## [0.23.0](https://github.com/9087/dsh-diff-approval/compare/v0.22.2...v0.23.0) (2026-09-14)

### Features

* **comment:** review a diff in place with inline comment threads ([818be9e](https://github.com/9087/dsh-diff-approval/commit/818be9e5480a0a98cd9836b4dec058f465ed630e))
* **host:** serve the comment-answering rules as a runtime skill ([2fe44f3](https://github.com/9087/dsh-diff-approval/commit/2fe44f3c27afdf1e84e1ca592ced7e3296eff3d6))
* **panel:** comment on the selection with Ctrl+K ([bfa4078](https://github.com/9087/dsh-diff-approval/commit/bfa4078d71761f15625c09f2b61c2c8f7d18b991))
* **panel:** give the folded file list a heavier glow and a soft fold ([465af4e](https://github.com/9087/dsh-diff-approval/commit/465af4eee393e2c1b5cb8d107c5ef3cceeb2758c))
* **panel:** put commenting behind a comment-mode preview switch ([5751220](https://github.com/9087/dsh-diff-approval/commit/57512206292182f4dfd53f98411f99b059766a22))
* **panel:** scroll the diff's own overlays on the compositor ([d9b1fc6](https://github.com/9087/dsh-diff-approval/commit/d9b1fc6f8f8169fbd2f43359102f3b8ae55d15ee))

### Bug Fixes

* **panel:** label the paths in the app font and restart the reveal ([7e1daad](https://github.com/9087/dsh-diff-approval/commit/7e1daad8da8dac0071cfb2fc4d8bc48981820353))
* **panel:** quiet the file-list row name and centre the row ([4a04a11](https://github.com/9087/dsh-diff-approval/commit/4a04a114eca7896ed9f95c617ae9e1a3299c44a3))

## [0.22.2](https://github.com/9087/dsh-diff-approval/compare/v0.22.1...v0.22.2) (2026-09-13)

### Bug Fixes

* **panel:** keep the file list's right margin with and without a scrollbar ([b04b82c](https://github.com/9087/dsh-diff-approval/commit/b04b82c60fb5f1aa87e25b65237e4c3ed3330e88))
* **panel:** open the add-path dialog above the folded file list ([09c5ebb](https://github.com/9087/dsh-diff-approval/commit/09c5ebb67dc49c53bed42709998c5c64458167a5))

## [0.22.1](https://github.com/9087/dsh-diff-approval/compare/v0.22.0...v0.22.1) (2026-09-13)

### Bug Fixes

* **panel:** drag the folded list on a touch screen, by its right edge ([a170753](https://github.com/9087/dsh-diff-approval/commit/a17075351992e5a121caab3ca6853bf6c15f9761))
* **panel:** fade the file-list knob while the pointer is away ([2ed6474](https://github.com/9087/dsh-diff-approval/commit/2ed64748883537bccef210a2504af0c82cc8d271))
* **panel:** give the folded list the docked list's right inset ([9bc52ab](https://github.com/9087/dsh-diff-approval/commit/9bc52abe51eb6431e7f52d54455af363a95a75df))
* **panel:** keep the caret out of a composer the panel covers ([ca9661b](https://github.com/9087/dsh-diff-approval/commit/ca9661b71165e8389339f4de8655d6b5a3d46da6))
* **panel:** keep what floats over the code view opaque while hovered ([91d319e](https://github.com/9087/dsh-diff-approval/commit/91d319ef2a02f64a133b43972107d1760f87c07d))
* **panel:** open a floating file list expanded, and stop its box measure looping ([c7d5eda](https://github.com/9087/dsh-diff-approval/commit/c7d5eda1f3e9234c9accdf23745bdc0c432624cf))

## [0.22.0](https://github.com/9087/dsh-diff-approval/compare/v0.21.0...v0.22.0) (2026-09-13)

### Features

* **panel:** remember the review's place, and never lose the panel ([6fa7b1f](https://github.com/9087/dsh-diff-approval/commit/6fa7b1f0d77a619039084c28d3f1bed204a0d380))

### Bug Fixes

* **panel:** keep the path bar scrollable without a bar in it ([d4e22fb](https://github.com/9087/dsh-diff-approval/commit/d4e22fb7035f99f03e9639af5c00850376030d81))

## [0.21.0](https://github.com/9087/dsh-diff-approval/compare/v0.20.1...v0.21.0) (2026-09-12)

### Features

* **panel:** advertise a button's chord wherever that button exists ([99d9930](https://github.com/9087/dsh-diff-approval/commit/99d99301d3d46145d2f000b983002e157d223af2))
* **panel:** drag the folded file list's width like the docked one ([f919bf0](https://github.com/9087/dsh-diff-approval/commit/f919bf0668941438857d64730eadf867c8dfe3ae))
* **panel:** float or dock the review panel, with per-edge coverage ([808a21e](https://github.com/9087/dsh-diff-approval/commit/808a21e463fc448d0db738df2d452ed785593e27))
* **panel:** open the review from the Session header, beside the app's controls ([98094d2](https://github.com/9087/dsh-diff-approval/commit/98094d24e136d3eefd23092ec706d1d0c168666c))
* **settings:** put the coverage switches in a group of their own ([9021d00](https://github.com/9087/dsh-diff-approval/commit/9021d00ef90f74eb530e5dc5b922e062b2cc6c66))

### Bug Fixes

* **panel:** keep the folded file list on the file view's box ([7329084](https://github.com/9087/dsh-diff-approval/commit/732908496ffb88128141a46be88ef19c96d24423))
* **panel:** never let the coverage insets squeeze the panel away ([a5bc485](https://github.com/9087/dsh-diff-approval/commit/a5bc485cf675605532052fde0e67894936334025))
* **settings:** hold the coverage switches in step with the panel ([fdf85bf](https://github.com/9087/dsh-diff-approval/commit/fdf85bf72fba85973edf5f9fee1b2426e25294e1))

## [0.20.1](https://github.com/9087/dsh-diff-approval/compare/v0.20.0...v0.20.1) (2026-09-12)

### Bug Fixes

* match the split view's horizontal scrollbar to the app's ([af109c4](https://github.com/9087/dsh-diff-approval/commit/af109c421382e709e525c8cd9286581e36bf4c17))
* stop declaring peer ranges that cannot admit prerelease builds ([6ad7ef4](https://github.com/9087/dsh-diff-approval/commit/6ad7ef44d548e68906005fa9d31d22e2caa62f12))

## [0.20.0](https://github.com/9087/dsh-diff-approval/compare/v0.19.3...v0.20.0) (2026-09-11)

### Features

* add a named file or directory to the pending list ([ceb18d6](https://github.com/9087/dsh-diff-approval/commit/ceb18d646ab4f684c35763a5c4afc75e962006ba))
* keep/revert Markdown preview change blocks ([bf9cb1a](https://github.com/9087/dsh-diff-approval/commit/bf9cb1a51da0205cc4d418b59d72d17ff616d94b))
* navigate the Markdown preview between change blocks ([b1eb37b](https://github.com/9087/dsh-diff-approval/commit/b1eb37ba9c6ffc244cf3c19d13afe572850577c7))
* remember the highlight language per file suffix ([9ec5f8a](https://github.com/9087/dsh-diff-approval/commit/9ec5f8a5b78897f59eeb725f1665e46cdda6531a))
* search the rendered Markdown preview ([be26730](https://github.com/9087/dsh-diff-approval/commit/be26730df50cd38eab498d6c3ecfeb9df6ff00bb))

### Bug Fixes

* align the settings spacing with the preference-row rhythm ([cce5ee4](https://github.com/9087/dsh-diff-approval/commit/cce5ee44ec5f3b886e69fd24a50464dbdb06e92e))
* gate the Markdown preview on the file being Markdown ([5d4f12c](https://github.com/9087/dsh-diff-approval/commit/5d4f12cc8236339191ad38c2c2ce97de6c4a3dbf))

### Performance Improvements

* highlight the diff a window at a time ([d8527d2](https://github.com/9087/dsh-diff-approval/commit/d8527d279e76a4b7de6c8af006e2b56efbf79695))

## [0.19.3](https://github.com/9087/dsh-diff-approval/compare/v0.19.2...v0.19.3) (2026-09-11)

### Features

* ask whether to remove a file after a whole-file keep/revert ([92cd1c9](https://github.com/9087/dsh-diff-approval/commit/92cd1c98104791a9e4b9a85a564d95e737007214))
* narrow the in-file search by case and whole word ([9ddc711](https://github.com/9087/dsh-diff-approval/commit/9ddc711c3a8c8baa228d2c9bfbb6f1526f2c1e1a))
* refresh one file's diff from the working tree ([9f267b6](https://github.com/9087/dsh-diff-approval/commit/9f267b60e792c604426ec42ec6cb2fb448374929))
* scope the search chords to the query box and unify Esc ([696f81a](https://github.com/9087/dsh-diff-approval/commit/696f81a4106a6dfcb00c078855c1a59ea0d5333b))
* scope the search narrowing chords to the bar and hint the chords ([9ba1ec2](https://github.com/9087/dsh-diff-approval/commit/9ba1ec2a3166c737c16954319ea8d0540ea5a229))

## [0.19.2](https://github.com/9087/dsh-diff-approval/compare/v0.19.1...v0.19.2) (2026-09-10)

### Bug Fixes

* mount the review channel when connection cannot resolve webServer ([0f4f530](https://github.com/9087/dsh-diff-approval/commit/0f4f53093c8c38790e411576d21c559d4dbbdf5d))

## [0.19.1](https://github.com/9087/dsh-diff-approval/compare/v0.19.0...v0.19.1) (2026-09-09)

### Bug Fixes

* copy the current file content, not the diff ([c35523f](https://github.com/9087/dsh-diff-approval/commit/c35523fd185c5fd32a62fec8aed0be9336a69cbc))
* match the fenced code-block background to the inline-code neutral gray ([b095fc0](https://github.com/9087/dsh-diff-approval/commit/b095fc01a08cd1c7596cdb555df2426e0dd0ef86))
* re-measure and re-center the source diff when leaving the Markdown preview ([0b92dd8](https://github.com/9087/dsh-diff-approval/commit/0b92dd8da484132870bb452701a5301b2ebc78ef))
* rename the source-view toggle to Switch to source in the Markdown preview ([da40a2b](https://github.com/9087/dsh-diff-approval/commit/da40a2ba505294d31caf56ae16b59b4276c35b9b))

## [0.19.0](https://github.com/9087/dsh-diff-approval/compare/v0.18.0...v0.19.0) (2026-09-08)

### Features

* bulk keep-all / revert-all as a single host call (one batch undo, no per-file churn) ([161909e](https://github.com/9087/dsh-diff-approval/commit/161909e072434a0870f7541ab60fcf4b7da7410e))
* gray placeholder block for Markdown preview images that cannot be inlined ([e0d53e4](https://github.com/9087/dsh-diff-approval/commit/e0d53e497123c846aec6fcf59d7656d6057cac66))
* limit Markdown preview content width to a configurable max (single=X, double=2X, default 800px) ([b671081](https://github.com/9087/dsh-diff-approval/commit/b671081521a8ab33ba6e74840bf2a5ff09f8f42b))
* markdown preview + word highlight + settings + icon ([d0bee7f](https://github.com/9087/dsh-diff-approval/commit/d0bee7f233de3db07f2755def4e952ade0facfbb))
* prompt remove-or-keep when a block keep/revert resolves the file's last change ([8be5419](https://github.com/9087/dsh-diff-approval/commit/8be54190fde81951f6b52598645c186ee64eaf17))
* quick-summon chord works even when focus is in an input or the composer ([5c9de9c](https://github.com/9087/dsh-diff-approval/commit/5c9de9c3a240b1fa3839e0c17edd39cb47f91ac4))

### Bug Fixes

* give each produced-file chip its own view-diff button ([9824c85](https://github.com/9087/dsh-diff-approval/commit/9824c8503bc139f6e15d707ef2697d638aef7a18))
* neutral-gray semi-transparent inline code chip in the Markdown preview ([fc373a1](https://github.com/9087/dsh-diff-approval/commit/fc373a16d7965c3dbeebf25fe98fea10f409eb25))
* remove a fully-resolved entry despite a line-ending-only difference (matches the diff view) ([d3cd1b9](https://github.com/9087/dsh-diff-approval/commit/d3cd1b9f18cfbb2fe3e4065f29b5c4dd8eea50c2))
* show the floating file list when the panel opens in Markdown preview ([75ba50f](https://github.com/9087/dsh-diff-approval/commit/75ba50feef63dbf627396b507e789e79be628e6a))
* suppress single-block toast on file open (re-click) ([172d418](https://github.com/9087/dsh-diff-approval/commit/172d418c513f2ef73b22328f1c4abac14ffc2e11))
* use the Markdown preview only for Markdown files ([963d71f](https://github.com/9087/dsh-diff-approval/commit/963d71ff43e214e4073d38515f1e00e387d35900))

## [0.18.0](https://github.com/9087/dsh-diff-approval/compare/v0.17.0...v0.18.0) (2026-09-07)

### Features

* diff-view customization with live preview and an HSV color picker ([27278f8](https://github.com/9087/dsh-diff-approval/commit/27278f87374ad3416d4b4390619068a51603fc6b))
* rename the keybindings settings group to Shortcuts and add a description ([a8c51c5](https://github.com/9087/dsh-diff-approval/commit/a8c51c5128f4dc2f02a39d4e37aca33c6aef87df))

### Bug Fixes

* hide the produced-file view-diff button when its chip is hidden ([21c890b](https://github.com/9087/dsh-diff-approval/commit/21c890bfb310d746941d9670ce4ba10da3cdd5d0))
* match produced-file chip path to pending path tolerantly (rel/abs, seps, case) ([03aa099](https://github.com/9087/dsh-diff-approval/commit/03aa099867622f3984ca947f3aa1958ccc23b0b1))
* prompt remove-or-keep on the last block and ride it on the keep/revert RPC ([6d6a8a4](https://github.com/9087/dsh-diff-approval/commit/6d6a8a4334a1af2b251d0a79e945f09983cdf67c))

## [0.17.0](https://github.com/9087/dsh-diff-approval/compare/v0.16.0...v0.17.0) (2026-09-06)

### Features

* add a view-diff action on produced files ([d0f58da](https://github.com/9087/dsh-diff-approval/commit/d0f58dae06ae7205fe0eb461bd8786c3d60db543))
* add diff search with word highlight, cursor-anchored start, and Esc layering ([17d3869](https://github.com/9087/dsh-diff-approval/commit/17d3869cd71a7d7bee805a7ea863f5cbbcdd51e1))
* add F3 / Shift+F3 search step and tooltips on the search buttons ([b39a624](https://github.com/9087/dsh-diff-approval/commit/b39a6241518d48e3fdf4ac1a12da42b0718092c4))
* expose a collapsed keybindings group in the settings ([d48b4f4](https://github.com/9087/dsh-diff-approval/commit/d48b4f499f69fd136748d479cae0604d3af20a9b))
* toast + shake the block at the keyboard wrap boundary ([e6a38f6](https://github.com/9087/dsh-diff-approval/commit/e6a38f61802ec40d2a962dc12ce53154f89be129))

### Bug Fixes

* append the copied reference to the composer draft instead of replacing it ([9005760](https://github.com/9087/dsh-diff-approval/commit/9005760c871d4dae67397da19a3be7cb2d6e74ad))
* apply the block-wrap boundary guard to toolbar and file re-click jumps ([abccbc9](https://github.com/9087/dsh-diff-approval/commit/abccbc9a8160ef3173afa7fb19acbdc65e342c8a))
* center the settings stepper +/− glyph and thin it ([129e313](https://github.com/9087/dsh-diff-approval/commit/129e313769e2bcd27c0261427ee961b085802ff4))
* clamp the current-block re-anchor at the scroller edges ([0e50138](https://github.com/9087/dsh-diff-approval/commit/0e501380bf69efd647f05490c37ecb49671bd8ae))
* clear the selection after a multi-block keep or revert ([c5e9986](https://github.com/9087/dsh-diff-approval/commit/c5e998629a9d1dd96e64b0650396dd5c8e2e0849))
* exclude diff line-number gutters from copied text ([016b483](https://github.com/9087/dsh-diff-approval/commit/016b4836f15e3118eff2e7a2317ce7cfc432779d))
* keep the copy-reference control out of the mobile file-guard heuristic ([914f989](https://github.com/9087/dsh-diff-approval/commit/914f989897964a22d70ffbef080d39f48e67f53f))
* normalize a change run to del-block then add-block ([9a37c9c](https://github.com/9087/dsh-diff-approval/commit/9a37c9cbccc199a782488d6497ef2c54167addc2))
* raise the block approval frame 2px so a slow hover doesn't drop it ([fd8f08f](https://github.com/9087/dsh-diff-approval/commit/fd8f08fe43e317872bee1a6eacb5967490c19c91))
* show copy-reference without wrapping parentheses in the status bar ([7ebc753](https://github.com/9087/dsh-diff-approval/commit/7ebc7532d44be0730b02e98d6da569fd773e43a7))
* show the single-column diff on switching back from split view ([9905763](https://github.com/9087/dsh-diff-approval/commit/9905763114b712e2229ec86d624f488b11f7a014))
* surface the just-resolved remove prompt reliably and consume its latch ([b018bab](https://github.com/9087/dsh-diff-approval/commit/b018bab90a6441b33750d4f4b22ec5c662035f39))
* unify the split approval frame step with the single-column wrap ([2f3290b](https://github.com/9087/dsh-diff-approval/commit/2f3290bc287b59b2d9751a14d7c750993a5027e3))

### Performance Improvements

* make the whole-file diff fast on large edited files ([3490c25](https://github.com/9087/dsh-diff-approval/commit/3490c25b09c7cc0d0137707fce6ef5505268d33a))

## [0.16.0](https://github.com/9087/dsh-diff-approval/compare/v0.15.0...v0.16.0) (2026-09-03)

### Features

* toggle the diff view between unified and side-by-side from the toolbar ([cd38252](https://github.com/9087/dsh-diff-approval/commit/cd38252d7d47a1348e7037568df4f41dc5c57c89))

### Bug Fixes

* read large VCS baseline blobs via git show with a per-command stdout budget ([75b6f91](https://github.com/9087/dsh-diff-approval/commit/75b6f91c4fbc57c65de9a5e0f16a66ab189867f5))
* surface the block approval frame on every pair of a similarity-aligned block ([6b8e83e](https://github.com/9087/dsh-diff-approval/commit/6b8e83ecfc140b95f282480f3dc59fc831178f7d))

## [0.15.0](https://github.com/9087/dsh-diff-approval/compare/v0.14.1...v0.15.0) (2026-09-02)

### Features

* intra-line word diff and similarity alignment in the split view ([4112aa7](https://github.com/9087/dsh-diff-approval/commit/4112aa74b0e6b5b1deb4b40ad4295f142f09f3c2))
* re-anchor diff-block navigation to the scroll position and make lead rows configurable ([9566714](https://github.com/9087/dsh-diff-approval/commit/9566714eaca4c5ff087ac196ad34a5315802af81))
* settings booleans use a toggle switch instead of a dropdown picker ([5255a25](https://github.com/9087/dsh-diff-approval/commit/5255a253057ead27a55137fe87ac1e18bc5d38d3))
* show the full diff path scrollable and drag-selectable ([5eff6c1](https://github.com/9087/dsh-diff-approval/commit/5eff6c1c9c89c9aad2eadbf295195d48adfe3738))

### Bug Fixes

* pin the per-block review frame to the diff viewport in single-column ([1dfe261](https://github.com/9087/dsh-diff-approval/commit/1dfe261ae179e81b7bc67597336a03406a2ff7e1))
* read large VCS blobs without the shell stdout cap ([155d775](https://github.com/9087/dsh-diff-approval/commit/155d77561228dccc701ecd3672f6fbf10ae792e4))
* strip auto-wrap's visual line breaks from copied diff text ([7ef2ddb](https://github.com/9087/dsh-diff-approval/commit/7ef2ddb0ed0ce4094ce71a660ab83b2c7c523d5e))

## [0.14.1](https://github.com/9087/dsh-diff-approval/compare/v0.14.0...v0.14.1) (2026-09-01)

### Bug Fixes

* keep selected diff rows mounted across scroll ([cc3e061](https://github.com/9087/dsh-diff-approval/commit/cc3e06102ee7d05512a52b67d63fd63d2266c878))
* keep the diff panel open when clicking the approval/permission card ([551b52f](https://github.com/9087/dsh-diff-approval/commit/551b52f6c9f2c2e44a36f4e416736f7cfca87cdd))
* throttle persistence writes to coalesce agent capture bursts ([08fb74c](https://github.com/9087/dsh-diff-approval/commit/08fb74c578121896f4b17a00669d7b1b86c898ef))

## [0.14.0](https://github.com/9087/dsh-diff-approval/compare/v0.13.1...v0.14.0) (2026-08-31)

### Bug Fixes

* keep the copy-reference selection when a drag lands on a line number ([0528410](https://github.com/9087/dsh-diff-approval/commit/05284102ecff7b39aaab4d939a4b4d0136e9712e))
* keep the entry removed after a whole-file keep (id must equal path) ([316fe41](https://github.com/9087/dsh-diff-approval/commit/316fe41525db94e5275524e54d1ba8db36603c8e))
* remap references against only the newest entry per path ([8f7ac56](https://github.com/9087/dsh-diff-approval/commit/8f7ac56c645ad3091655bfa7f669d2437a894f36))

## [0.13.1](https://github.com/9087/dsh-diff-approval/compare/v0.13.0...v0.13.1) (2026-08-31)

### Bug Fixes

* don't expire references on a trailing-newline-only drift ([e2b03b9](https://github.com/9087/dsh-diff-approval/commit/e2b03b9d3e3bb7ce6536468f5153a0592c9bcb5a))

## [0.13.0](https://github.com/9087/dsh-diff-approval/compare/v0.12.0...v0.13.0) (2026-08-30)

### Features

* auto-paste reference to composer without clipboard write or toast ([e77ff41](https://github.com/9087/dsh-diff-approval/commit/e77ff413841ffd24012f03c623cd0036ad14e3bc))
* cycle pending files with Ctrl+Tab / Ctrl+Shift+Tab ([b933950](https://github.com/9087/dsh-diff-approval/commit/b933950da7f337f21466ae2c13c3922cdedbe84c))
* keep fully-resolved files listed and prompt remove-or-keep ([ab5ff8f](https://github.com/9087/dsh-diff-approval/commit/ab5ff8f355d84b7570ab7b8e6d2cb6a8784bea70))
* keep/revert selected diff blocks via a selection frame ([cf8f893](https://github.com/9087/dsh-diff-approval/commit/cf8f8939dbb077c0561e766509dd5df85f048bf5))
* portal the diff panel out of the sidebar and align sidebar behavior ([fb0c8f5](https://github.com/9087/dsh-diff-approval/commit/fb0c8f5d4f466c4cd95261696903b29007859abb))
* quick-summon chord (Ctrl+D) toggles the review panel, Esc closes ([21d5493](https://github.com/9087/dsh-diff-approval/commit/21d54935971b5ca6c02049e5e0376dbc94d6d7c1))
* remap stale references in queued messages ([66dbd67](https://github.com/9087/dsh-diff-approval/commit/66dbd6751b0916d6a908f6cdaf5dcea474805ee5))
* wrap references in (path:line) and remap them as files change ([57bb1e1](https://github.com/9087/dsh-diff-approval/commit/57bb1e1c54a9d9b14a2f1191df955db07e4db2de))

### Bug Fixes

* disable mobile text autosizing in the diff view ([99c570d](https://github.com/9087/dsh-diff-approval/commit/99c570db2c50cb9ba5125bc085d901da6b8ebf62))
* preserve scroll position when the diff refreshes ([d5bdd45](https://github.com/9087/dsh-diff-approval/commit/d5bdd450cb1f5cd2d36fc3d6d6e4232dc47cd2dd))

## [0.12.0](https://github.com/9087/dsh-diff-approval/compare/v0.11.0...v0.12.0) (2026-08-28)

### Features

* add opt-in side-by-side split diff view ([9d5902e](https://github.com/9087/dsh-diff-approval/commit/9d5902ede08bfbb256269a58942f37c6ef2408e4))
* advance to the next diff block after a single-block keep/revert ([b5033c5](https://github.com/9087/dsh-diff-approval/commit/b5033c585c624e997c0eeaed86c73d598dfc2844))
* leave two rows of lead above the focused block in split view ([06d6960](https://github.com/9087/dsh-diff-approval/commit/06d696054f295596b3c4e6cc35c75dce74974d1d))
* per-side line references for split view selection (Ctrl+L) ([6d53d7e](https://github.com/9087/dsh-diff-approval/commit/6d53d7e21feabcf8378f7a9f6ea5c6f3bf36c09d))

### Bug Fixes

* make split-view block keep/revert clickable ([81bb54f](https://github.com/9087/dsh-diff-approval/commit/81bb54fb6c794633a6696ca3614fa85e5a134f2d))
* replay split-view block flash on every focus change ([56952ae](https://github.com/9087/dsh-diff-approval/commit/56952aefd9ef9087d2ca4cc2402bc6103ad13997))

## [0.11.0](https://github.com/9087/dsh-diff-approval/compare/v0.10.0...v0.11.0) (2026-08-27)

### Features

* stack multi-plugin sidebar footer actions, deferring to dsh-footer-order ([94e0542](https://github.com/9087/dsh-diff-approval/commit/94e05426578e72c32afd141067ceff9e9c762320))

### Bug Fixes

* normalize line endings and revert files to their current EOL ([38391bc](https://github.com/9087/dsh-diff-approval/commit/38391bcee2eb782af7b7f70b102ef5cc9bdebe40))

## [0.10.0](https://github.com/9087/dsh-diff-approval/compare/v0.9.0...v0.10.0) (2026-08-25)

### Features

* add per-language auto-wrap with precise VSCode-style wrapping ([6fabb82](https://github.com/9087/dsh-diff-approval/commit/6fabb8205bf5d260248b49066345886972063921))
* add prev/next diff buttons to the floating block actions frame ([a6f6d19](https://github.com/9087/dsh-diff-approval/commit/a6f6d19ae0b3be932176ba138daf928dd0bbd173))
* collapse the file list to a floating card constrained to the code scroll box ([e96a5b9](https://github.com/9087/dsh-diff-approval/commit/e96a5b979db177535fab3fbe852da5e9475f60f2))
* keep the floating file list open when picking a file ([4cdbde3](https://github.com/9087/dsh-diff-approval/commit/4cdbde3c8dd53715ece7c9229511ff7841efa128))
* order the pending file list by file name in the panel ([8b9bb98](https://github.com/9087/dsh-diff-approval/commit/8b9bb98e7cc36f111f1acedfd7e41f8d488f7bd1))
* wrap on a Unicode line-break model with configurable tab width ([b55e777](https://github.com/9087/dsh-diff-approval/commit/b55e77781c4f4cc305facbd1a03794f9299306e2))

### Bug Fixes

* keep the hovered block keep/revert frame inside the content bottom ([3b9fafd](https://github.com/9087/dsh-diff-approval/commit/3b9fafd6fd238f5c4bb7af5bd3f87a6371a74a85))

## [0.9.0](https://github.com/9087/dsh-diff-approval/compare/v0.8.0...v0.9.0) (2026-08-24)

### Features

* keep the pending panel open when every change has been handled ([f397d73](https://github.com/9087/dsh-diff-approval/commit/f397d73f17f1bd1a1ddaa38254a1008696165877))
* sense external file changes and fold them into undo/redo ([c5586f8](https://github.com/9087/dsh-diff-approval/commit/c5586f88b0c02234c8097542f5df5cf0d3d80af5))
* show the Ctrl+Up/Down block-jump shortcut in the prev/next diff tooltips ([4c2205d](https://github.com/9087/dsh-diff-approval/commit/4c2205d8c13ddf546349a6304a4816c54709acf0))

### Bug Fixes

* scroll long files to the first change block on open ([d5672b0](https://github.com/9087/dsh-diff-approval/commit/d5672b04df3aaad3bc5ffeeac6f45879183c5232))

## [0.8.0](https://github.com/9087/dsh-diff-approval/compare/v0.7.0...v0.8.0) (2026-08-23)

### Features

* add a panel settings button that opens the Diff Approval settings section, and turn the paste-on-copy preference into an Agent-preset-style On/Off picker. ([6a07724](https://github.com/9087/dsh-diff-approval/commit/6a07724ec0c658d7c2cf9e494a06859429ffd4fd))
* add Keep-all and Revert-all actions to the file list footer. ([0cafe8a](https://github.com/9087/dsh-diff-approval/commit/0cafe8aa3dc4e419a3b8d28c113900429b672ba4))
* adopt externally modified file content into the tracked baseline so the panel diff stays current. ([5ae07c1](https://github.com/9087/dsh-diff-approval/commit/5ae07c1acd1d02677e5d1672fc0b18c8eea3d41a))
* auto-paste a copied reference into the composer, toggled from a DSH Settings section. ([9b4c5f0](https://github.com/9087/dsh-diff-approval/commit/9b4c5f0eb861042933544810513ff0ed926c9419))
* import the workspace's local git/svn/p4 changes from the empty state, undoable as one action, with an opt-in untracked-files preference. ([c07ff5c](https://github.com/9087/dsh-diff-approval/commit/c07ff5c1c96e48628469a60e6ab4cefff9860a08))
* jump between diff blocks with Ctrl+Up/Down, make the diff body focusable, and flash the focused block on open and each switch. ([0bf4f6d](https://github.com/9087/dsh-diff-approval/commit/0bf4f6d77504ee7e3a195455d752aa699c4990ef))
* make keep/revert undoable with Ctrl+Z / Ctrl+Y, and unify the panel shortcuts as global window-capture chords. ([b10672f](https://github.com/9087/dsh-diff-approval/commit/b10672fd40326d6cfde4ed5dc960e289987c448c))
* make undo/redo focus the affected file and stay reachable after bulk actions with a close grace. ([2df3f29](https://github.com/9087/dsh-diff-approval/commit/2df3f29a879454e02f19744782a0442bd0beca4a))
* toast keep/revert failures, and keep the block flash inside the scroll viewport with a height clamp and ruler clearance. ([e56ccb6](https://github.com/9087/dsh-diff-approval/commit/e56ccb642376708033fb666ef156a86d4f42eedc))

### Bug Fixes

* fill the fullscreen diff panel seam with a sidebar-colored backdrop. ([09cac5d](https://github.com/9087/dsh-diff-approval/commit/09cac5df0b69ca21502f746103b8474d56f73af1))
* gray out the pending button while no reviewable session exists, including a freshly created blank one. ([18f8ec2](https://github.com/9087/dsh-diff-approval/commit/18f8ec29cd18a06733566fbb6e60d162e22c1599))
* keep the focused-block flash pinned to the diff viewport and settled before paint. ([cc4761b](https://github.com/9087/dsh-diff-approval/commit/cc4761be824599a39c086896a482bce416207cd3))
* keep the whole-file Keep/Revert buttons visually steady while busy, dropping the flashy processing state. ([1970106](https://github.com/9087/dsh-diff-approval/commit/197010627ac6accb00ac5c4b397d26eb0615ef94))
* match the footer pending button to the live settings trigger geometry (42px row, 2px outward margin). ([9727249](https://github.com/9087/dsh-diff-approval/commit/972724926fc3efb0ebb64e5bc64bb4d9de32ec0f))
* pass the per-session sandbox policy to revert writes and surface keep/revert failures inline instead of the full error screen. ([6ce69c6](https://github.com/9087/dsh-diff-approval/commit/6ce69c6d34e7262013b1c378c22ed6cf919fd8b0))

## [0.7.0](https://github.com/9087/dsh-diff-approval/compare/v0.6.0...v0.7.0) (2026-08-20)

### Features

* add an in-file search bar to the code view, opened via a toolbar button or Ctrl+F. ([b53cf1e](https://github.com/9087/dsh-diff-approval/commit/b53cf1e2d87bc90da842318bf54140fee04d2189))
* anchor the per-block actions frame to the block's bottom edge and pad the diff bottom so it is never clipped. ([cf0ced7](https://github.com/9087/dsh-diff-approval/commit/cf0ced7966c24a3f81daf3ea6bc040ed788447a0))
* re-clicking the already-open file in the list jumps to the next diff block. ([699578e](https://github.com/9087/dsh-diff-approval/commit/699578e691499d368f06af6474db9686f84ada8e))
* show only the current session's diff files in the review panel. ([d4fd2dd](https://github.com/9087/dsh-diff-approval/commit/d4fd2dd80d42257361cdd37005d4becbe3fc14b7))
* show the hovered block's position among the file's diff blocks. ([0a02a19](https://github.com/9087/dsh-diff-approval/commit/0a02a190e024c86654d9ef36bbce9e1a15a7df60))

## [0.6.0](https://github.com/9087/dsh-diff-approval/compare/v0.5.0...v0.6.0) (2026-08-19)

### Features

* add per-block keep/revert via hover actions on each diff block. ([8ff56d4](https://github.com/9087/dsh-diff-approval/commit/8ff56d42de505aaf1501176f517c60587c7d3676))
* polish panel chrome and switch copied references to workspace-relative paths. ([9d87f06](https://github.com/9087/dsh-diff-approval/commit/9d87f06435e706aa444d3175b2367c926f395c55))

### Bug Fixes

* count only current-file line numbers in the copied line reference. ([b36e277](https://github.com/9087/dsh-diff-approval/commit/b36e277feab87c925818b4f96612696633c99c68))
* halve the overview ruler width so the scrollbar thumb stays visible. ([b80ef20](https://github.com/9087/dsh-diff-approval/commit/b80ef20609293b79fce7a0bbd9e1f7197afb5d1e))
* keep the default arrow cursor on the diff scrollbar. ([7982fa3](https://github.com/9087/dsh-diff-approval/commit/7982fa38b3311b48b77b27d38d2e1092e2df06f1))

## [0.5.0](https://github.com/9087/dsh-diff-approval/compare/v0.4.0...v0.5.0) (2026-08-18)

### Features

* add a fullscreen expand toggle that pins the panel to the window edge and persists. ([6a3d506](https://github.com/9087/dsh-diff-approval/commit/6a3d50617a41d6440e0d93f435bc0565920a778e))
* overlay changed-line markers on the diff scrollbar as an overview ruler. ([68e5c7a](https://github.com/9087/dsh-diff-approval/commit/68e5c7afb765e43a710292d13173d0af25b2c147))

### Bug Fixes

* align the pending-changes entry height with the live settings trigger. ([7f75685](https://github.com/9087/dsh-diff-approval/commit/7f756851aa3a733e255a85cf3e1ef9921fd30654))
* re-center the focused diff block on every jump even with a single block. ([a946644](https://github.com/9087/dsh-diff-approval/commit/a946644d9a88eb5148ee541a3961a0d10ebcf3d3))
* use a curated alphabetical grammar list in the highlight picker. ([369a12d](https://github.com/9087/dsh-diff-approval/commit/369a12db911633d3a1c65fdcfdd6e94635438b10))

### Performance Improvements

* cap highlight cost with line/time limits, whole-file degradation, and a tokenize cache. ([638aeba](https://github.com/9087/dsh-diff-approval/commit/638aeba82b434d417101e116719b4ee284ec31e4))
* virtualize the diff list to a viewport window and memoize rows. ([26bb6b4](https://github.com/9087/dsh-diff-approval/commit/26bb6b4e25bb5c42b5c42bcf5e8fff3de936af3a))

## [0.4.0](https://github.com/9087/dsh-diff-approval/compare/v0.3.0...v0.4.0) (2026-08-17)

### Features

* add a selection status bar with line-reference copy, Ctrl+L shortcut, and a highlight-language picker. ([2fd67eb](https://github.com/9087/dsh-diff-approval/commit/2fd67eb405429d52e33fbba4615e06342a3e2f55))
* keep the review panel clear of the composer seat and close it via outside click or a quiet header button. ([e73ad5f](https://github.com/9087/dsh-diff-approval/commit/e73ad5fe0e87e73b6fe9e5a0b4ce1d55f3667ba4))
* single-select file list with auto-advance, basename rows, and header open/reveal actions. ([c58f58e](https://github.com/9087/dsh-diff-approval/commit/c58f58e2813f2ec6d2b0581c83c37c380bdaebee))

### Bug Fixes

* hydrate pending changes at the workspace level so they survive a restart with a fresh session id. ([1bc6ff6](https://github.com/9087/dsh-diff-approval/commit/1bc6ff6c3d531fdc916438339fd0826cfa9e235b))

### Performance Improvements

* defer syntax highlighting a tick so selecting a file never blocks on tokenization. ([565caa2](https://github.com/9087/dsh-diff-approval/commit/565caa206ccbf710373981b6188dee4e1dd4b1e1))

## [0.3.0](https://github.com/9087/dsh-diff-approval/compare/v0.2.0...v0.3.0) (2026-08-16)

### Features

* capture str_replace_editor mutations through the fs intent seams. ([406165d](https://github.com/9087/dsh-diff-approval/commit/406165d618cc549120ea84f6a6f157b04696e52c))
* split the review panel with a resizable file list, adaptive geometry, and open/reveal actions. ([c1b237d](https://github.com/9087/dsh-diff-approval/commit/c1b237d50b984a959b513ed73226a5abc01aae72))

### Bug Fixes

* pin the npm registry and regenerate the lockfile for CI. ([9fc13c9](https://github.com/9087/dsh-diff-approval/commit/9fc13c9e1ed39ffe02a24e82ba4a6720b52936ed))

## 0.2.0 (2026-08-16)

### Features

* Add DeepSeek Harness pending-change review plugin: whole-file diff Keep/Revert, persistence, and dsh.bundle manifest. ([dd8c053](https://github.com/9087/dsh-diff-approval/commit/dd8c053b8814776a7e726a8f7d4b74957f663d81))

### Bug Fixes

* Render the pending-changes badge icon in collapsed sidebar mode. ([75f5db8](https://github.com/9087/dsh-diff-approval/commit/75f5db88e0e6ebb43cb78f211a5627e6765de624))
