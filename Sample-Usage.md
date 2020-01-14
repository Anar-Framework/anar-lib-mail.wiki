```

	@Autowired
	private MailService mailService;

	public void sendSample() {
		try {
			MailBuilder
					mailBuilder = new MailBuilder();
			mailBuilder.setSubject("Test Mail");
			mailBuilder.appendToText("<p>For <b>Test</b> Purpose</p>");
			mailBuilder.setFrom("sender@mail.com");
			mailBuilder.addTo("receiver@mail.com");

			String attachmentPath = "/data/mail-sender/dummy.txt";
			String attachmentName = "changed_name.txt";
			boolean attachmentAdded = mailBuilder.addAttachment(attachmentPath, attachmentName);

			if (attachmentAdded) {
				mailService.send(mailBuilder);
			}

		} catch (Exception e) {
			log.error("Failed to send mail", e);
		}
	}

```