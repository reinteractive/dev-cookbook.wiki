# Waiting for an Email to be sent in a feature spec

Waiting for the system to send an email that you need to confirm is valid while doing a feature spec can result in trying to add `sleep(1)` calls or `wait_for_ajax` etc. None of these are reliable.  Instead use the Capybara max wait time attribute and poll `ActionMailer::Base` until the email arrives, like this:

```
def wait_for_email(&block)
  initial_count = ActionMailer::Base.deliveries.count
  yield
  Timeout.timeout(Capybara.default_max_wait_time) do
    loop do
      break if ActionMailer::Base.deliveries.count > initial_count
      sleep(0.05)
    end
  end
  ActionMailer::Base.deliveries.last
end
```

and then use like this:

```
it "sends an email with an invite link" do
  email = wait_for_email do
    click_button('Sign Up')
  end
  expect(email.body.to_s).to have_text('Welcome to our SaaS!')
end
```

