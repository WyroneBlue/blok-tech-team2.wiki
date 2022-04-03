Onderzocht door: [Danique](https://github.com/daniquemois)
<h1>Getting started</h1>
Het mooie aan Node mailer is dat ze alles stap voor stap uitleggen via hun website: <a href="https://nodemailer.com/about/">Nodemailer</a>

Nodemailer is een module voor node.js applicaties en hiermee zijn ze begonnen in 2010. Hiervoor was er namelijk nog geen makkelijke manier van het zenden van mailtjes binnen je code. Nodemailer heeft een MIT License en hieronder zal ik uitleggen hoe ik het heb geinstalleerd.

<section>
<h1>Installatie</h1>

Om te beginnen met nodemailer moet je ervoor zorgen dat je in je terminal in het juiste mapje zit. Dat is eigenlijk stap 1. Stap 2 is om de juiste code in de terminal te typen
```
$npm install nodemailer
```

Als je dit kan ben je namelijk al op de helft. Ik vind het persoonlijk fijn om altijd even te controleren of de installatie goed is gegaan, dit doe ik door in mijn package.json te kijken, hij zal verschijnen bij dependencies.

</section>

<section>
<h1>Het vervolg</h1>
Nu moeten we er nog voor zorgen dat het gaat werken. Nodemailer geeft je een hele ingewikkelde uitziende code:

```js
"use strict";
const nodemailer = require("nodemailer");

// async..await is not allowed in global scope, must use a wrapper
async function main() {
  // Generate test SMTP service account from ethereal.email
  // Only needed if you don't have a real mail account for testing
  let testAccount = await nodemailer.createTestAccount();

  // create reusable transporter object using the default SMTP transport
  let transporter = nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false, // true for 465, false for other ports
    auth: {
      user: testAccount.user, // generated ethereal user
      pass: testAccount.pass, // generated ethereal password
    },
  });

  // send mail with defined transport object
  let info = await transporter.sendMail({
    from: '"Fred Foo 👻" <foo@example.com>', // sender address
    to: "bar@example.com, baz@example.com", // list of receivers
    subject: "Hello ✔", // Subject line
    text: "Hello world?", // plain text body
    html: "<b>Hello world?</b>", // html body
  });

  console.log("Message sent: %s", info.messageId);
  // Message sent: <b658f8ca-6296-ccf4-8306-87d57a0b4321@example.com>

  // Preview only available when sending through an Ethereal account
  console.log("Preview URL: %s", nodemailer.getTestMessageUrl(info));
  // Preview URL: https://ethereal.email/message/WaQKMgKddxQDoou...
}

main().catch(console.error);

```

Dit is veel te veel tekst en kan veel simpeler. Maar we gaan beginnen bij het begin. We willen eerst nodemailer oproepen. In het bestand controllers/authorization.js staat de functie account aanmaken. Hierin willen wij dus gaan werken. Het aanroepen doe ik zo:
```js
const nodemailer = require("nodemailer");
```

Dan gaan we nu de code toevoegen aan de saveUser functie. Het spreekt heel erg voor zich. Voor dit project moest ik wel een emailadres aanmaken omdat Nodemailer en google niet goed samenwerken. Ik heb gebruikt van hotmail en wij hebben dus het practige emailadres: matchtaurant@hotmail.com

```js
const saveUser = async (req, res) => {

	let hashedPassword;
	bcrypt.genSalt(saltRounds, (err, salt) => {
		bcrypt.hash(req.body.password, salt, async(err, hash) => {
			hashedPassword = hash;
			const savedUser = await User.create({
				username: req.body.username,
				name: req.body.name,
				email: req.body.email,
				password: hashedPassword,
				region: req.body.region,
			})

			session = req.session
			session.authUser = savedUser
			let transporter = nodemailer.createTransport({
				service: "hotmail",
				auth: {
				  user: "matchtaurant@hotmail.com",
				  pass: "Bloktech",
				},
			  });
			
			  transporter.sendMail({
				from: '"Matchtaurant" <matchtaurant@hotmail.com>', // this is the sender
				to: savedUser.email, // this is the receiver
				subject: "You are now part of Matchtaurant!", // subject of the email
				text: "Hi " + savedUser.username + ", welcome to the Matchtaurant community!", // text in the email
			  });
			res.redirect('/');

		});

	});
}
```
</section>
<section>
<h1>Spambot</h1>
<img src="https://i.postimg.cc/VL9FHBqR/image.png" width="30%">
<p>Hotmail werd niet blij toen ik wel 2(!!!) mailtjes had gestuurd via deze manier. Na een beetje rond te kijken op google kwam ik erachter dat gmail wél werkt, als je de privacy settings aanpast. Dus als het goed is werkt hij nog. Ik kan hem ook omzetten naar de testomgeving, maar dat is toch echt wel veel minder cool dan dit.</p>
</section>
