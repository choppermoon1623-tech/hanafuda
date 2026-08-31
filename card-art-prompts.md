# 札画像の生成記録

方式: 内蔵 image_gen。画像編集はすべて画像生成ツールで実施。既存の月別イラストを参照し、26画像を追加作成。生成後、画像をこのプロジェクトにコピーしています。

旧画像は assets/cards、新画像は assets/cards-v2 に保存しています。完成版では既存10画像と新規26画像の計36図柄を48枚に対応させます。同月・同種のかす札のみ図柄を共用します。

## 共通プロンプト

Use case: precise-object-edit. Asset type: one production-ready Japanese hanafuda card front, flat 2D illustration, portrait 2:3. Input image 1 is the existing card style reference and edit target. Keep its rounded black outer edge, thin double gold border, deep midnight navy textured paper, fine gold linework and elegant vermilion accents. Preserve the monthly botanical motif, but change the depicted card category exactly as requested below. The image will appear only 65-100px wide in a real playable game: its defining symbol must be LARGE, legible and visually unmistakable. The result must be one single full card filling the image, no table surface, no perspective, no sheet of cards. No UI badge, no title, no number, no watermark. 

## 個別プロンプト

### 01-pine-ribbon.png

参照: assets/cards/01-pine.png

JANUARY PINE RED POETRY RIBBON (松に赤短). Remove the crane and the large sun disk completely. Feature pine branches framing a LARGE LONG NARROW rectangular VERMILION PAPER POETRY STRIP, hanging diagonally from the top into the lower middle. This is a traditional tanzaku strip of paper, not a bow, not tied cloth, not a banner. Red strip is at least 20 percent of card width and 60 percent of height and carries vertical elegant ivory calligraphy with exact text 「あかよろし」. Keep plants and textured navy background visible. Only pine and the red poetry strip: no animals, no crane, no sun or moon.

### 01-pine-plain.png

参照: assets/cards/01-pine.png

JANUARY PINE PLAIN / KASU CARD. Remove the crane, the huge red sun circle, and all animal and bird forms. Only elegant pine branches with recognizable fan clusters of needles in gold and restrained deep green on midnight navy. Simple botanicals with open dark negative space in the upper half, gold pine trunk flowing through the lower half. Absolutely NO bird, animal, sun, moon, person, ribbon, paper strip, banner, text or red circle. This is a modest low-value plant-only card, visibly quieter than the ornate crane card.

### 08-moon-geese.png

参照: assets/cards/08-moon.png

AUGUST SUSUKI AND GEESE / TANE CARD (芒に雁). Remove the entire giant full moon disk completely. Add THREE LARGE FLYING WILD GEESE in a diagonal descent through the upper half, ivory and gold wings and bodies, black necks, clearly recognizable as geese at thumbnail size, each at least one third the card width. Below them retain the elegant golden susuki pampas grasses and curved black hill from the input, on deep midnight navy. No moon or sun disks, no ribbons, no text, no people. The flying geese are the distinctive main subject.

### 11-willow-swallow.png

参照: assets/cards/11-willow.png

NOVEMBER WILLOW AND SWALLOW / TANE CARD (柳に燕). Remove the umbrella, the human figure, and the arched bridge completely. Feature ONE LARGE CLEAR BARN SWALLOW with deeply forked tail, ivory breast, black-and-gold wings and a vermilion throat, swooping across the center. Its wings should span 65 percent of the card width. Fine weeping willow fronds descend from the top and edges, a few gold rain lines and subdued water ripples below. No people, umbrella, bridge, frog, sun, moon, or ribbon. Main subject is the large bird, unlike the rain-man bright card.

### 02-plum-plain.png

参照: assets/cards/02-plum.png

PLAIN BOTANICAL KASU CARD for 02-plum. Remove the bush warbler bird AND the large circular moon. The complete image contains ONLY plum branches with five-petal red and ivory blossoms, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 02-plum-ribbon.png

参照: assets/cards/02-plum.png

TRADITIONAL HANA­FUDA TANZAKU RED PAPER STRIP CARD for 02-plum. Remove the bush warbler bird AND the large circular moon. Botanical background: plum branches with five-petal red and ivory blossoms. Main subject is ONE LARGE LONG NARROW rectangular vermilion RED PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. On the strip, vertical elegant ivory calligraphy with EXACT text 「あかよろし」. No other writing. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 03-cherry-plain.png

参照: assets/cards/03-cherry.png

PLAIN BOTANICAL KASU CARD for 03-cherry. Remove the entire hanging red theatre curtain, tassel, patterned fabric and gold curtain panels. The complete image contains ONLY flowering cherry branches with soft pink five-petal blossoms, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 03-cherry-ribbon.png

参照: assets/cards/03-cherry.png

TRADITIONAL HANA­FUDA TANZAKU RED PAPER STRIP CARD for 03-cherry. Remove the entire hanging red theatre curtain, tassel, patterned fabric and gold curtain panels. Botanical background: flowering cherry branches with soft pink five-petal blossoms. Main subject is ONE LARGE LONG NARROW rectangular vermilion RED PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. On the strip, vertical elegant ivory calligraphy with EXACT text 「みよしの」. No other writing. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 04-wisteria-plain.png

参照: assets/cards/04-wisteria.png

PLAIN BOTANICAL KASU CARD for 04-wisteria. Remove the swallow bird AND red sun disk. The complete image contains ONLY long cascading purple wisteria flower clusters and gold stems, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 04-wisteria-ribbon.png

参照: assets/cards/04-wisteria.png

TRADITIONAL HANA­FUDA TANZAKU RED PAPER STRIP CARD for 04-wisteria. Remove the swallow bird AND red sun disk. Botanical background: long cascading purple wisteria flower clusters and gold stems. Main subject is ONE LARGE LONG NARROW rectangular vermilion RED PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 05-iris-plain.png

参照: assets/cards/05-iris.png

PLAIN BOTANICAL KASU CARD for 05-iris. Remove the entire wooden bridge, railings and posts. The complete image contains ONLY deep indigo iris blossoms and tall sword-shaped green leaves, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 05-iris-ribbon.png

参照: assets/cards/05-iris.png

TRADITIONAL HANA­FUDA TANZAKU RED PAPER STRIP CARD for 05-iris. Remove the entire wooden bridge, railings and posts. Botanical background: deep indigo iris blossoms and tall sword-shaped green leaves. Main subject is ONE LARGE LONG NARROW rectangular vermilion RED PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 06-peony-plain.png

参照: assets/cards/06-peony.png

PLAIN BOTANICAL KASU CARD for 06-peony. Remove ALL butterflies and all insects. The complete image contains ONLY lush red and ivory peony blossoms with broad gold-edged leaves, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 06-peony-ribbon.png

参照: assets/cards/06-peony.png

TRADITIONAL HANA­FUDA TANZAKU BLUE PAPER STRIP CARD for 06-peony. Remove ALL butterflies and all insects. Botanical background: lush red and ivory peony blossoms with broad gold-edged leaves. Main subject is ONE LARGE LONG NARROW rectangular saturated cobalt BLUE PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 07-clover-plain.png

参照: assets/cards/07-clover.png

PLAIN BOTANICAL KASU CARD for 07-clover. Remove the boar and all animals. The complete image contains ONLY arching branches of Japanese hagi bush clover, little red and ivory pea-shaped blossoms and small oval leaves, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 07-clover-ribbon.png

参照: assets/cards/07-clover.png

TRADITIONAL HANA­FUDA TANZAKU RED PAPER STRIP CARD for 07-clover. Remove the boar and all animals. Botanical background: arching branches of Japanese hagi bush clover, little red and ivory pea-shaped blossoms and small oval leaves. Main subject is ONE LARGE LONG NARROW rectangular vermilion RED PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 08-moon-plain.png

参照: assets/cards/08-moon.png

PLAIN BOTANICAL KASU CARD for 08-moon. Remove the giant circular moon completely, and all birds. The complete image contains ONLY golden susuki pampas grass tufts and a curved black hill, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 09-chrysanthemum-plain.png

参照: assets/cards/09-chrysanthemum.png

PLAIN BOTANICAL KASU CARD for 09-chrysanthemum. Remove the red sake cup completely, any bowls and vessels. The complete image contains ONLY ivory and gold chrysanthemum blossoms, leafy stems, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 09-chrysanthemum-ribbon.png

参照: assets/cards/09-chrysanthemum.png

TRADITIONAL HANA­FUDA TANZAKU BLUE PAPER STRIP CARD for 09-chrysanthemum. Remove the red sake cup completely, any bowls and vessels. Botanical background: ivory and gold chrysanthemum blossoms, leafy stems. Main subject is ONE LARGE LONG NARROW rectangular saturated cobalt BLUE PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 10-maple-plain.png

参照: assets/cards/10-maple.png

PLAIN BOTANICAL KASU CARD for 10-maple. Remove the deer completely, all antlers and all animal silhouettes. The complete image contains ONLY branches of pointed red and orange Japanese maple leaves over subtle gold water ripples, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 10-maple-ribbon.png

参照: assets/cards/10-maple.png

TRADITIONAL HANA­FUDA TANZAKU BLUE PAPER STRIP CARD for 10-maple. Remove the deer completely, all antlers and all animal silhouettes. Botanical background: branches of pointed red and orange Japanese maple leaves over subtle gold water ripples. Main subject is ONE LARGE LONG NARROW rectangular saturated cobalt BLUE PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 11-willow-plain.png

参照: assets/cards/11-willow.png

PLAIN BOTANICAL KASU CARD for 11-willow. Remove the person, umbrella, bridge, swallow, frog and ALL animals and structures. The complete image contains ONLY gold weeping willow branches, diagonal rain and subdued water ripples, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 11-willow-ribbon.png

参照: assets/cards/11-willow.png

TRADITIONAL HANA­FUDA TANZAKU RED PAPER STRIP CARD for 11-willow. Remove the person, umbrella, bridge, swallow, frog and ALL animals and structures. Botanical background: gold weeping willow branches, diagonal rain and subdued water ripples. Main subject is ONE LARGE LONG NARROW rectangular vermilion RED PAPER POETRY STRIP, hanging diagonally through the middle. It is a flat tanzaku sheet with square ends, NOT a gift bow, not cloth, not an undulating ribbon. The strip must cover at least 20 percent of width and 60 percent of height so the category is instantly obvious at small size. The colored paper strip is completely BLANK: absolutely no letters, calligraphy, designs or seals on it. Surround the paper with the monthly flowers, enough navy negative space. No animals, birds, insects, person, umbrella, bridge, sake cup, vessel, curtain, sun or moon disk. No bow knots.

### 12-paulownia-plain.png

参照: assets/cards/12-paulownia.png

PLAIN BOTANICAL KASU CARD for 12-paulownia. Remove the phoenix bird completely, all feathers and animal forms. The complete image contains ONLY purple paulownia blossoms and broad heart-shaped paulownia leaves with gold veins, modest composition in lower half with open midnight navy negative space in upper half. Make the plant recognizable but the card distinctly quieter and simpler than the reference. Absolutely NO bird, insect, animal, person, umbrella, bridge, cup, vessel, curtain, bow, paper strip, banner, lettering, circle, sun or moon. Botanical illustration only, in the same textured gold/navy art series.

### 02-plum-warbler.png

参照: assets/cards/02-plum.png

FEBRUARY PLUM AND BUSH WARBLER TANE CARD. Change only this: remove the large pale full moon circle completely, filling its area with continuous dark navy textured paper and small plum blossoms. Keep the large singing bush warbler as the unmistakable central subject, surrounded by plum blossoms. Preserve its gold and warm ivory illustration, border, and composition. No moon, no sun disk, no ribbon or paper strip, no text.

### 04-wisteria-cuckoo.png

参照: assets/cards/04-wisteria.png

APRIL WISTERIA AND LESSER CUCKOO TANE CARD (藤に不如帰). Replace the small swallow with a LARGE clearly recognizable flying CUCKOO in the central/lower half: gray-brown back, ivory breast with fine dark horizontal bars, long rounded tail, broad rounded wings; NO forked tail and NO red throat. Enlarge this bird to at least 60 percent of card width. Retain cascading purple wisteria clusters around its upper edges and dark navy and gold aesthetic. Remove the red sun disk. No moon, sun, ribbons, text, or other birds. Only wisteria and a large cuckoo.

