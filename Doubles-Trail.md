## Simple Stubs

When testing one object, you may find that the other objects it interacts with get in the way. For example, when testing a controller, it can be cumbersome to ensure the model is used correctly:

```
describe PostsController do
  describe "#index" do
    it "finds the 10 latest published posts" do
      10.times { |i| create(:post, :published, title: "published#{i}") }
      create(:post, published: false, title: "unpublished")

      get :index

      expect(assigns[:posts].map(&:title)).to match_array(%w(
        published0 published1 published2 published3 published4 published5
        published6 published7 published8 published9
      ))
    end
  end
end
```

In this example, the setup and verification phases become complex and hard to follow because we need to re-test the logic to find 10 published posts, even though this logic is already implemented and tested in the model layer.

We can use stubs to clean it up:

```
describe PostsController do
  describe "#index" do
    it "finds the 10 latest published posts" do
      posts = double("latest_published")
      allow(Post).to receive(:latest_published).and_return(posts)

      get :index

      expect(assigns[:posts]).to eq(posts)
    end
  end
end
```

The posts variable above is called a "stub," which is a kind of "test double."

You can create test doubles in RSpec by using the double method:

```
posts = double("latest_published")
```

This creates an object that stands in for an actual list of published posts; it's like a stunt double for your actual object. Using the double method is very similar to calling Object.new, but tests that use doubles will fail with much clearer error messages. The "latest_published" string above is simply a name which will be used in test failure messages.

You can stub out a method on any object (including a test double) by using allow:

```
allow(Post).to receive(:latest_published).and_return(posts)
```

This changes the Post class to return posts whenever latest_published is called. Stubbed methods will revert to their regular behavior after each test runs.

Using the double and allow methods, you can create simple stubs.

In this exercise, you'll use simple stubs to clean up some tests.

### Exercise instructions

After running bin/setup, edit spec/dashboard_spec.rb and look for test logic which is duplicated from spec/post_spec.rb. Use double and allow to create a stub for posts and eliminate this duplication.

## Stubs with Constraints

When stubbing out a method, sometimes the arguments to that method are important for producing the correct result. For example, you may want to make sure a query has a LIMIT clause set on it:

```
Post.limit(per_page)
```

This stub won't be enough:

```
allow(Post).to receive(:limit).and_return(posts)
```

Calling limit with a different number (or even no number at all!) would still cause this test to pass. You need to set a constraint on the arguments:

```
allow(Post).to receive(:limit).with(10).and_return(posts)
```

In this exercise, you'll use with in order to test methods with important arguments.

### Exercise instructions

After running bin/setup, edit spec/dashboard_spec.rb and use double, allow, and with to clean up test logic duplicated from spec/post_spec.rb.

## Setting Expectations with Mocks

You've already learned how to create and use stubs with the double and allow methods. Stubs can be used to unit test objects which use query methods from other objects:

```
describe Signup do
  context "#email" do
    it "delegates to the user" do
      user = double("user")
      allow(user).to receive(:email).and_return("user@example.com")
      signup = Signup.new(user: user)

      expect(signup.email).to eq(user.email)
    end
  end
end
```

In this example, we're testing that the Signup class uses the value from the email method on User. We call email a "query method," because it asks a question ("hey user, what is your email?") but doesn't tell the user to do anything.

In real life, however, your objects will also have command methods: methods which mutate or perform other side effects. When testing these methods, stubs will not suffice.

Here's an example of attempting to use a stub to test that we're invoking the update_attributes method on a user:

```
describe Signup do
  context "#update_attributes" do
    it "sets attributes on the user" do
      user = double("user")
      allow(user).to receive(:update_attributes)
      signup = Signup.new(user: user)

      signup.update_attributes(email: "new_user@example.com")
    end
  end
end
```

Although the test will pass if Signup correctly calls update_attributes, it will also pass if update_attributes is never called at all. This is where a mock comes in.

A mock is just like a stub, except that it doesn't just allow methods to be invoked; it expects it.

Here's the same test using a mock:

```
describe Signup do
  context "#update_attributes" do
    it "sets attributes on the user" do
      user = double("user")
      expect(user).to receive(:update_attributes).
        with(email: "new_user@example.com")
      signup = Signup.new(user: user)

      signup.update_attributes(email: "new_user@example.com")
    end
  end
end
```

Mocks are auto-verifying. You set the expectation when mocking out the method, and RSpec will automatically verify that all mocked methods were invoked as expected at the end of the test. If the update_attributes method is never invoked, the test will fail.

In this exercise, you'll use mocks to verify that a command method is invoked as expected.

### Exercise instructions

After running bin/setup, edit spec/signup_spec.rb and refactor the tests to use mocks instead of hitting the database.

Use expect when necessary to test command methods, and use allow when you only need to use the return value.

## Verifying Expectations with Spies

Mocks allow us to verify that our doubles receive messages as expected, but they muddle up our tests by setting expectations out of order:

```
describe PostsController  do
  describe "#edit" do
    it "redirects to the created post when published" do
      # Setup
      post = create(:post)
      allow(post).to receive(:published?).and_return(true)
      attributes = { "title" => "example" }

      # Setup? Verification? Both?
      expect(Post).to receive(:create).with(attributes).and_return(post)

      # Exercise
      post :create, post: attributes

      # Verification
      expect(response).to redirect_to(post_url(post))
    end
  end
end
```

As you can see, the mocks merge the verification steps into the setup, making it harder to understand exactly what's being tested.

They also make it more difficult to extract useful methods for test setup:

```
it "redirects to the edit page when unpublished" do
  post = create(:post)
  allow(post).to receive(:published?).and_return(false)
  allow(Post).to receive(:create).and_return(post)

  post :create, post: {}

  expect(response).to redirect_to(edit_post_url(post))
end
```

This spec has a very similar setup to the first, but we can't easily extract a method without also re-verifying the behavior from the first test, which would be over-testing.

This is where test spies become useful. With a spy, you first create a stub (using allow), and then verify it after the exercise (using expect). Rewriting the first example using a spy makes it much clearer:

```
describe PostsController  do
  describe "#edit" do
    it "redirects to the created post when published" do
      # Setup
      post = create(:post)
      allow(post).to receive(:published?).and_return(true)
      allow(Post).to receive(:create).and_return(post)
      attributes = { "title" => "example" }

      # Exercise
      post :create, post: attributes

      # Verification
      expect(Post).to have_received(:create).with(attributes)
      expect(response).to redirect_to(post_url(post))
    end
  end
end
```

Using spies also makes it easier to extract repeated setup steps, because the verification steps are separate:

```
describe PostsController  do
  describe "#edit" do
    it "redirects to the created post when published" do
      post = stub_created_post(published?: true)
      attributes = { "title" => "example" }

      post :create, post: attributes

      expect(Post).to have_received(:create).with(attributes)
      expect(response).to redirect_to(post_url(post))
    end

    it "redirects to the edit page when unpublished" do
      post = stub_created_post(published?: false)

      post :create, post: {}

      expect(response).to redirect_to(edit_post_url(post))
    end
  end

  def stub_created_post(published:)
    create(:post).tap do |post|
      allow(post).to receive(:published?).and_return(published)
      allow(Post).to receive(:create).and_return(post)
    end
  end
end
```

In this exercise, you'll rewrite the Signup specs again, this time using spies instead of mocks.

### Exercise instructions

After running bin/setup, edit spec/signup_spec.rb and refactor the tests to use stubs and spies, using allow, expect, and have_received.

After refactoring both tests, look to see if there are any methods you can extract to factor out similar setup.

## Testing Flexible Interactions with Fakes

Stubs, mocks, and spies can be used to test almost any interaction between two objects. However, the rigid nature of message expectations sometimes can lead to brittle tests.

Further, stubs are not terribly convenient or intuitive to share between tests, so it's easy to end up with duplicated code or awkward extractions.

Lastly, for some interactions, the failure messages you receive from stubs, mocks, and spies may not tell you much about what you're doing wrong.

For these rare cases, there's one last type of test double: a fake.

Unlike previous doubles, you don't create fakes by using double. In fact, there's no explicit support for fakes in RSpec at all. That's because fakes are just plain old Ruby objects which you inject into the object you're testing, so no framework is necessary (or possible).

This means that you can make your fakes behave however you want. It also means you have to implement them entirely yourself.

Here's an example of an awkward test using stubs and spies:

```
describe SearchForm  do
  describe "#results" do
    it "builds a search and returns its results" do
      search = double("search")
      results = double("results")
      allow(Search).to receive(:new).and_return(search)
      allow(search).to receive(:author_word).and_return(search)
      allow(search).to receive(:title_word).and_return(search)
      allow(search).to receive(:to_a).and_return(results)
      form = SearchForm.new(title: "one two", author: "Billy Idol")

      expect(form.results).to eq(results)
      expect(search).to have_received(:author_word).with("Billy")
      expect(search).to have_received(:author_word).with("Idol")
      expect(search).to have_received(:title_word).with("one")
      expect(search).to have_received(:title_word).with("two")
    end
  end
end
```

The order of most of these methods is unimportant, but the last method (to_a) must be called last. Although RSpec allows you to specify the order of invocations, this situation is tricky: you can either enforce a strict order in the tests, even though it should be flexible, or you can allow any order, which would allow for a broken implementation.

Here's the same test using a fake:

```
describe SearchForm  do
  describe "#results" do
    it "builds a search and returns its results" do
      search = FakeSearch.new
      allow(Search).to receive(:new).and_return(search)
      form = SearchForm.new(title: "one two", author: "Billy Idol")

      expect(form.results.criteria).to eq(
        author_words: %w(Billy Idol),
        title_words: %w(one two)
      )
    end
  end
end
```

This reads much more clearly, but there's a downside; you now need to implement FakeSearch:

```
class FakeSearch
  def initialize(criteria = nil)
    @criteria = criteria || {
      author_words: [],
      title_words: []
    }
  end

  def author_word(word)
    new_words = @criteria[:author_words] + [word]
    self.class.new(@criteria.merge(author_words: new_words))
  end

  def title_word(word)
    new_words = @criteria[:title_words] + [word]
    self.class.new(@criteria.merge(title_words: new_words))
  end

  def results
    Results.new(@criteria)
  end

  class Results
    attr_reader :criteria

    def initialize(criteria)
      @criteria = criteria
    end
  end
end
```

Fakes are costly in terms of development time, so it's best to try testing with stubs, mocks, and spies first. If you can't find a comfortable way to use them, try a fake.

In this exercise, you'll use a fake to test interactions with a common and awkward object: Ruby's Logger.

### Exercise instructions

After running bin/setup, edit spec/signup_spec.rb and take a look at the stubs and spies in place for testing logger interactions.

Change the log level for a successful signup from :info to :debug, changing the test first so as to follow test-driven development. Notice the failure message you receive after updating the expectation.

Replace the logger stubs and spies in spec/signup_spec.rb with a new fake logger. You can add the fake as a new class in spec/support/fake_logger.rb.

Change the log level for a failed signup from :error to :fatal. Again, change the test first so that you see the failure message. Adjust the fake until the failure message makes it very clear what you must change to make the test pass, and then make the test pass.

## Verifying Mailers with Test Doubles

Now that you've learned how to use stubs, mocks, spies, and fakes, it's time to pull it all together.

Most Rails applications have at least one mailer, and test doubles are a great way to verify that a mailer is being used without relying on information in the mailer, such as the subject.

In this exercise, you'll test-drive using a mailer from the Signup class, using stubs, mocks, spies, and fakes as appropriate to verify that the mailer is used correctly.

### Exercise instructions

After running bin/setup, edit spec/signup_spec.rb.

Use stubs, mocks, and spies as appropriate to test-drive a delivery of the SignupMailer. After creating the account and user, the Signup#save method should call SignupMailer.signup(account: account, user: user). Consider in each case whether you actually need to verify a message using a mock or spy, or if you can simply use a stub.

Next, use TDD and test doubles to verify that Signup#save writes an info level message to the log after delivering the mailer. The logged message should include the subject from the delivered mailer. Consider whether to use stubs, mocks, spies, fakes, or some combination of several.