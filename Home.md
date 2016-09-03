### Welcome to the phpcaptcha wiki!


**php captcha class for security check for human usage **
 _**Usage **_: 
_ Your Captcha image src should point to captcha.php_

 **Check** :
_ compare your user input with $_SESSION['secret']_

** Example check**
`if(!empty($_POST['input']) && $_POST['input'] == $_SESSION['secret']){`
			`echo 'good';`
		`}else{`
			`echo 'wrong';`
		`}`
