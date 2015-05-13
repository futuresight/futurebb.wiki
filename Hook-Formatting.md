In the extension directory, include a file called "hooks.php" which uses the following format:
`<?php
//this example requires usernames to be >= 10 characters when registering
$hooks = array();
$hooks['review-registration'] = array(
	'review-registration' => function($args) {
		global $errors;
		if (strlen($args['username']) < 10) {
			$errors[] = 'Your username must be >=10 characters';
			return false;
		}
	}
);`