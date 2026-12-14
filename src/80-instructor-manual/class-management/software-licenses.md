```{seo}
:description: Manage Duckietown software licenses for a class. Choose a plan, share seats with students, reclaim licenses, and manage your subscription in the Duckietown Hub.
:keywords: Duckietown Hub, software licenses, institutional user, instructor plan, seat codes, class management
```

```{needget}

- A [Duckietown account](setup-account-duckietown-hub)

- Access to [Duckietown Hub plans](https://hub.duckietown.com/plans/?plan=institutional)

- (optional) Instructor license

---

- Managing student licenses


```

(instructor-software-licenses)=
# Software licenses for your class

Each person using Duckietown in a class needs an __Institutional User__ license, including the instructor. The optional __Instructor__ plan adds teaching resources and support. You can buy seats for the whole class from one account and give each student a code to redeem in their own account.

If your institution has already purchased licenses by purchase order, sign in with your institutional email and open __Plans__ to find them. To purchase new seats with a purchase order, reach out to your contact at Duckietown, or [fill up this form](https://contact.duckietown.com/request-a-quote). 

If your instructor gave you a code, go directly to [Redeem a seat](redeem-class-seat).

## Verify your Hub account

Licenses activate after having validated the email address associated with your Duckietown Hub account. 

1. Sign in to the [Duckietown Hub](https://hub.duckietown.com/signin/). If you have several accounts, use the one associated with the institutional email used for the purchase. Duckietown staff might have created an account for that address if you purchased licenses before registering, in which case you will have received a notification email from `admin@duckietown.com` with an activation link.
2. Open [__Profile__](https://hub.duckietown.com/profile/). If your email is marked __not verified__, select __Send verification email__ and follow the link in the message.
3. Return to __Profile__ and check that __verified__ appears next to your email address.

```{figure} ../../_images/instructor-manual/software-licenses/verify-email.png
:align: center
:alt: The unverified email status and Send verification email button on the Profile page.

Request a verification link from your profile.
```

## Choose a plan and seat count

| Plan | Who needs it? |
| --- | --- |
| Institutional User | Each student and instructor using Duckietown at a school, or university. |
| Instructor | Instructors who want the additional teaching resources and support. Each instructor on this plan also needs an active Institutional User license. |
| Independent User | Individuals using Duckietown outside of companies, for personal and non-commercial purposes. |

1. Open __Plans__, select __Institutional__, and choose __Every 6 months__ or __Yearly__.
2. Select __Subscribe__ under the plan you need. At checkout, use __Qty__ to set the number of seats and select __Update__. The first seat belongs to the purchasing account. For example, if you teach 20 students and get the Institutional User seats yourself, select __21__.
3. Review the quantity and billing details, complete the required fields, and select __Subscribe__. Return to __Profile__ to check the plan icon next to your name.
4. If you also want the Instructor plan, activate your Institutional User license first. In __Plans__, open __Institutional__, select __Inactive__ to see plans you can add, and subscribe to __Instructor__. Count only the people who need instructor access when choosing this quantity.

```{figure} ../../_images/instructor-manual/software-licenses/plan-options.png
:align: center
:alt: Institutional tab selected with Every 6 months and Yearly billing options below it.

Choose the billing interval before subscribing.
```

## Assign seats to students

On __Plans__, scroll to __Seats and Codes__ and find __Institutional User__. __Your seat__ belongs to the subscription holder. Each additional available seat has its own share code.

1. Select __Copy__ beside an available seat, or __Copy available share codes__ to copy the unused codes together.
2. Send one different code to each student. Ask each student to redeem it using their own verified Hub account.
3. Return to __Seats and Codes__. Once a student redeems a code, its row changes to __Claimed seat__.

```{figure} ../../_images/instructor-manual/software-licenses/seats-and-codes.png
:align: center
:alt: Seats and Codes lists the holder's seat, a claimed seat with a Reclaim button, and available seats with Copy and Regenerate buttons.

Use the row for the seat you want to manage. The share codes are hidden here.
```

## Assign seats to additional instructors

1. In __Plans → Seats and Codes__, find the __Instructor__ plan. Select __Copy__ beside an available seat and send that code to one colleague. Use a different Instructor code for each additional instructor.
2. Ask each colleague to sign in to their own verified Hub account. If they also need an Institutional User seat, send them a separate code from the __Institutional User__ plan and have them redeem it first.
3. Once their Institutional User license is active, each colleague can [redeem their Instructor code](redeem-class-seat). Return to the __Instructor__ plan under __Seats and Codes__ to confirm that the seat appears as __Claimed seat__.

(redeem-class-seat)=
## Redeem a seat

1. Sign in to your own Duckietown Hub account and verify your email on __Profile__. If your account has __Independent User__ access, you cannot redeem an Institutional User or Instructor code until that access ends.
2. Open __Plans__ and scroll to __Redeem Code__. Paste the share code you received and select __Redeem__.
3. Check __Your Claimed Seat__ on the same page to confirm that you have the assigned license.

```{figure} ../../_images/instructor-manual/software-licenses/redeem-code.png
:align: center
:alt: Redeem Code field with a Redeem button on the right.

Enter your individual share code on the Plans page.
```

## Reassign seats and replace codes

| What you want to do | Where to do it |
| --- | --- |
| Return a seat you claimed | Under __Plans → Your Claimed Seat__, select __Give up seat__, then __Yes__. You lose access through that seat. The subscription holder receives a new code to share. |
| Take back a seat you assigned | Under __Plans → Seats and Codes__, select __Reclaim__ beside the claimed seat and confirm. The previous holder loses access through that seat, and a new code becomes available. |
| Replace an unused code | Under __Plans → Seats and Codes__, select __Regenerate__ beside the available seat and confirm. The old code stops working. Send the new one to the intended recipient. |

```{figure} ../../_images/instructor-manual/software-licenses/give-up-seat.png
:align: center
:alt: Confirmation dialog explaining that giving up a seat ends access and generates a new share code for the subscription owner.

Students can release their own seat when they leave the class.
```

## Change the number of seats

As the subscription holder, open __Plans → Seats and Codes__. Under the relevant plan, set __Seats__ to the new total and select __Update__. Before selecting __Yes__, review the impact:

- Increasing the total charges the prorated amount immediately. New share codes appear only after payment succeeds.
- Decreasing the total removes unused codes first. If more seats must be removed, the Hub revokes claimed seats starting with the newest claim. Check whether the new total can accommodate everyone who still needs access before confirming.

## Cancel a subscription

1. From the account that owns the active subscription, open __Plans__ and select __Manage plan__.
2. In the billing portal, select __Cancel subscription__, choose a reason, and select __Continue to cancellation__.
3. Select __Cancel subscription__ to confirm, then __Return to Duckietown__.

The plan stays active until the end of the billing cycle. After that date, its icon disappears from __Profile__.
