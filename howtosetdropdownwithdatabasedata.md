SET DROPDOWN WITH DATABASE DATA (example 2 fields)
--------------------------------------------
### ADD DROPDOWN OPTIONS TO ECCCORE
Edit file: ecc-system\ecccore.php, around line 490, add these arrays:

	'dropdownPerspective' => array(
		0 => '1st-person',
		1 => '3rd-person',
		2 => 'Audio game',
		3 => 'Behind view',
		4 => 'Birds-eye view',
		5 => 'Side view',
		6 => 'Text-based / Spreadsheet',
		7 => 'Top-down',
	),

	'dropdownVisual' => array(
		0 => '2D scrolling',
		1 => 'Cinematic camera',
		2 => 'Fixed / Flip-screen',
		3 => 'Free-roaming camera',
		4 => 'Isometric',
	),	

### LOAD DROPDOWN OPTIONS FROM ECCCORE
Edit file: ecc-system\ecc.php, around line 7840 (funtion: loadEccConfig), add:

	$this->dropdownPerspective = $mngrValidator->getEccCoreKey('dropdownPerspective');
	$this->dropdownVisual = $mngrValidator->getEccCoreKey('dropdownVisual');


### ADD TO GUI > 2 rows and 2 columns with items:

* Static labels (left side)

_media_nb_info_perspective_

_media_nb_info_visual_

* Event boxes (right side)

_GtkEventBox > nbMediaInfoStatePerspectiveEvent_

_GtkEventBox > nbMediaInfoStateVisualEvent_

### TRANSLATE GUI STATIC LABELS
* Add labels to translation file

Edit file: ecc-system\translations\[LANGUAGE]\i18n_meta.php, around line 90, in the META array, add:

	/* 1.20 */
	'lbl_perspective' =>
		"Perspectief",	
	'lbl_visual' =>
		"Visueel",	

* Load Labels from translation file(s)

Edit file: ecc-system\ecc.php, around line 8480, add:

		$this->setSpanMarkup($this->infotab_lbl_perspective, I18N::get('meta', 'lbl_perspective'), false, 'b', false);
		$this->setSpanMarkup($this->infotab_lbl_visual, I18N::get('meta', 'lbl_visual'), false, 'b', false);

### FILL GUI LABELS WITH DATA

Edit file: ecc-system\ecc.php, around line 3085, add:

`$this->setSpanMarkup($this->media_nb_info_perspective, $romMeta->getPerspective());`

`$this->setSpanMarkup($this->media_nb_info_visual, $romMeta->getVisual());`

`$this->setSpanMarkup($this->media_nb_info_gameplay, $romMeta->getGameplay());`


### ADD COLUMN TO ROM METADATA CHECKSUM
Edit file: ecc-system\manager\model\RomMeta.php, around line 130 ($checksumInclude array), add:

`  'perspective',`

`  'visual',`

`  'gameplay',`

### GET METADATA FROM DATABASE
around line 386 (function fillFromDatabase), add:

`  $this->setPerspective($dbEntry['md_perspective']);`

`  $this->setVisual($dbEntry['md_visual']);`

`  $this->setGameplay($dbEntry['md_gameplay']);`

### ADD NEW DATA TO SQL FIELDS
Edit file: ecc-system\manager\cTreeviewData.php, around line 60 ($sqlFields), add:

`  md.perspective as md_perspective,`

`  md.visual as md_visual,`

`  md.gameplay as md_gameplay,`