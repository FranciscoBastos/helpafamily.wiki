## The third issue

## The issue

This last [issue](https://github.com/margaritahumanitarian/helpafamily/issues/337) aims to create the hero section donation component. They currently have a placeholder component there, but they intend for us to take the code from that component and create a new one that takes in the name, email, and amount to pre-populate the striped page after clicking donate - fills in the form in the image bellows and sends the request to the backend. To help us, they have the following design [Figma File](https://www.figma.com/file/nLwxUWpunk8SgvjVpyE2gd/MHF-Boards?node-id=0%3A1).

<img width="1440" alt="141011566-02b87edc-3da2-428c-a357-790da75a3f36" src="https://user-images.githubusercontent.com/44166746/170532247-22fda30f-a9f5-45b3-980e-ab14f7110b05.png">

### How important is it?

This issue is quite important because this component is not functional yet - we have noticed that while developing the test plan, they had confirmed that on the issue's comments. Furthermore, this component is essential so that the organization can get the donor's information and the amount he wants to donate to the payment API and for the record. So this issue is of a higher degree than the last two.

## Requirements

For this issue, the main requirement is to follow the Figma design and implement the following user story: "As a Margarita foundation, I want to get the donor information and amount so I can identify the donor and make the transaction." Lastly, the final concern that we should have is to create a general donation component to be utilized by other components that will default to all causes. So we must consider the other component's architectures so other modules can reutilize ours.

## Additional design elements

### Source code files

In order to fix this issue, we needed to change a few files:

- hooks/useStripeSessionWithUserInfo.js
- pages/api/create-stripe-session.js
- components/email/InteractiveSection.js
- components/email/EmailCaptureHelper.js
- components/email/EmailCapture.js
- components/PrimaryLayout.js
- components/MainDonation.js
- components/HeroSectionModified.js
- components/HeroSectionModified.js
- components/CardsLayout.js

| Hooks  |  Pages  | Components/email  | Components/form |
| ---  | ---  | ---  | --- |
| <img width="303" alt="stripe" src="https://user-images.githubusercontent.com/93655840/170682799-2079fe80-8171-4b65-8b67-a358e89412e1.png">   | <img width="315" alt="pages:api" src="https://user-images.githubusercontent.com/93655840/170682839-d1c41b6f-e1cd-4042-80ae-4e77765863b0.png">   | <img width="309" alt="components:email" src="https://user-images.githubusercontent.com/93655840/170682865-14fa32a8-f747-4c92-85ac-29ff09fcb185.png">  |  <img width="305" alt="componets3" src="https://user-images.githubusercontent.com/93655840/170682932-0543f682-c4fc-4c6a-b025-6a858b27bd44.png">

### Fix source code



- ###### After the fix

| Home Page  | Payment Page  |
| ---  | --|
|<img width="1678" alt="Captura de ecrã 2022-05-27, às 11 57 34" src="https://user-images.githubusercontent.com/93655840/170686939-f12f3e43-f1c2-4033-8e17-61c3c61012f4.png">|<img width="1677" alt="Captura de ecrã 2022-05-27, às 11 57 48" src="https://user-images.githubusercontent.com/93655840/170686945-5d687d98-872c-4c66-9904-9d932868360f.png">




```javascript
import React from 'react';
import { useRouter } from 'next/router';

const dollarsToCentsMultiplier = 100;

const useStripeSessionWithUserInfo = () => {
  const [isPending, setIsPending] = React.useState(false);
  const router = useRouter();

  const handleSubmit = async ({ name, email, amount }) => {
    setIsPending(true);

    const response = await fetch('/api/create-stripe-session', {
      body: JSON.stringify({
        name: name,
        email: email,
        amount: amount * dollarsToCentsMultiplier,
      }),
      headers: {
        'Content-Type': 'application/json',
      },
      method: 'POST',
    });

    const result = await response.json();

    setIsPending(false);
    router.push(result.url);
  };

  return [handleSubmit, isPending];
};

export default useStripeSessionWithUserInfo;

```


Added  customer_email: req.body.email,

```javascript
import { StatusCodes } from 'http-status-codes';

const stripe = require('stripe')(process.env.STRIPE_SECRET_KEY);

export default async function stripeCheckoutSessionCreate(req, res) {
  const session = await stripe.checkout.sessions.create({
    payment_method_types: ['card'],
    line_items: [
      {
        price_data: {
          currency: 'usd',
          product_data: {
            name: `Help ${req.body.cause}`,
          },
          unit_amount: req.body.amount,
        },
        quantity: 1,
      },
    ],
    metadata: {
      cause: `Help ${req.body.cause}`,
    },
    // mode: 'subscription',
    mode: 'payment',
    success_url: process.env.SUCCESS_URL,
    cancel_url: process.env.CANCEL_URL,
    customer_email: req.body.email,
  });

  res.status(StatusCodes.OK).json({ url: session.url });
}
```

```javascript
 import React from 'react';
import clsx from 'clsx';

import InputFormControl from './form/InputFormControl';
import Modal from './Modal';
import useStripeSessionWithUserInfo from '../hooks/useStripeSessionWithUserInfo';

export default function MainDonation() {
  const [modalText, setModalText] = React.useState('');
  const [isModalOpen, setModalOpen] = React.useState(false);
  const [amount, setAmount] = React.useState(0);
  const [email, setEmail] = React.useState('');
  const [name, setName] = React.useState('');
  const [handleSubmit, isPending] = useStripeSessionWithUserInfo();

  const hideModal = () => setModalOpen(false);

  const showModal = (message) => {
    setModalText(message);
    setModalOpen(true);
  };

  const handleSubmitForm = async (event) => {
    event.preventDefault();

    if (!name) {
      showModal('Please choose a name');
      return;
    }
    if (!email) {
      showModal('Please choose an email');
      return;
    }
    if (!amount) {
      showModal('Please choose an amount to give');
      return;
    }

    await handleSubmit({ name, email, amount });
  };

  return (
    <>
      <form onSubmit={handleSubmitForm}>
        <div className="p-6  bcolor mb-5 card  bg-base-100 space-y-3 text-black">
          <h2 className="card-title text-color" data-theme="light">
            {'Give Today'}
          </h2>
          <label className="input-labelText"> {'Name'}</label>
          <InputFormControl
            className="input-color"
            id="name"
            onChange={setName}
            value={name}
          />
          <label className="input-labelText"> {'Email'}</label>
          <InputFormControl
            className="input-color"
            id="email"
            onChange={setEmail}
            value={email}
          />

          <label className="input-labelText"> {'Amount'}</label>
          <InputFormControl
            className="input-color"
            id="amount"
            onChange={setAmount}
            value={amount}
          />
          <div className="pb-5" />
          <button
            aria-label="donate-btn"
            type="submit"
            className={clsx('btn-accent rounded-none  m-5', {
              loading: isPending,
            })}
          >
            {'Donate Now'}
          </button>
        </div>
      </form>
      <Modal isOpen={isModalOpen} onClose={hideModal}>
        {modalText}
      </Modal>

      <style jsx>{`
        .bcolor {
          background: rgba(26, 30, 30, 0.48);
          box-shadow: 4px 4px 17px rgba(0, 0, 0, 0.25);
          border-radius: 9px;
          border-color: rgba(0, 0, 0, 0.25);
        }

        .text-color {
          font-family: 'Roboto';
          font-style: normal;
          font-weight: 400;
          font-size: 36px;
          line-height: 42px;
          color: #ffffff;
        }

        .input-labelText {
          text-align: left;
          color: #ffffff;
        }

        .input-color {
          background: #f7f7f7;
          opacity: 0.7;
          border-radius: 2px;
        }
      `}</style>
    </>
  );
}

```

Modified the    <HeroSectionModified image={image} main={main} />
```javascript
import PropTypes from 'prop-types';
import React from 'react';

import Footer from './Footer';
import HeroSectionModified from './HeroSectionModified';
import Navbar from './Navbar';
import { useContextTheme } from './ThemeContext';

export default function PrimaryLayout({ main = false, image, children }) {
  const { backgroundColor, textColor } = useContextTheme();
  return (
    <>
      <div className={`flex flex-col min-h-screen ${backgroundColor}`}>
        <Navbar />
        <main className={`flex-grow ${backgroundColor} text-${textColor}`}>
          <HeroSectionModified image={image} main={main} />
          {children}
        </main>
        <Footer />
      </div>
    </>
  );
}

PrimaryLayout.propTypes = {
  children: PropTypes.node.isRequired,
};

```

```javascript
import Image from 'next/image';
import React from 'react';

import MainDonation from './MainDonation';

function HeroSectionModified({ main = false, image, inNeed = false }) {
  return (
    <div className={`text-center ${!main && 'hero-content'} md:m-auto`}>
      {main && (
        <div className="hero-image-container">
          <Image
            alt="Background"
            className="hero-image"
            layout="fill"
            objectFit="cover"
            src={image}
          />
        </div>
      )}
      <div className={main && 'hero'}>
        <div className="w-lg p-5">
          <div className="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 md:gap-x-8 gap-y-5 items-center">
            {!main && (
              <div className="md:col-span-1">
                <Image
                  alt="Margarita Humanitarian Foundation"
                  height={180}
                  src="/images/MHF-Color-300x300.png"
                  width={180}
                />
              </div>
            )}
            {main && <div className="bg-image-filter" />}
            <div className={`md:col-span-${main ? '2' : 1} p-10 z-10`}>
              <h1
                className={`text-3xl ${
                  main && 'md:text-5xl text-white '
                } font-extrabold m-4 max-w-lg`}
              >
                {'Help A Family Today'}
              </h1>
              <p
                className={`md:text-xl m-5 ${
                  main && 'text-white text-opacity-90'
                } leading-tight max-w-lg`}
              >
                {
                  'Many families are struggling to pay their bills and put food on the table. Help out today in the community.'
                }
              </p>
            </div>
            <div
              className={`${!main && 'sm:col-span-2 '} md:col-span-1 max-w-md`}
            >
              <MainDonation inNeed={inNeed} />
            </div>
          </div>
        </div>
      </div>
      <style jsx>{`
        .bg-image {
          z-index: -10;
        }
        .bg-image-filter {
          position: absolute;
          z-index: 0;
          top: 80px;
          left: 0;
          min-height: 85vh;
          width: 100%;
          background: linear-gradient(
            to right bottom,
            rgba(54, 38, 9, 0.6),
            rgba(20, 81, 116, 0.3)
          );
          object-fit: cover;
        }
        .hero {
          min-height: 85vh;
        }
        .hero-image-container {
          min-height: 85vh;
          width: 100%;
          position: absolute;
          z-index: 0;
        }
        .hero-image {
          position: relative;
        }
      `}</style>
    </div>
  );
}

export default HeroSectionModified;

```

```javascript
import React, { useState } from 'react';
import Image from 'next/image';
import { SVGPlane } from '../SVGBackgrounds';
import { useContextTheme } from '@components/ThemeContext';
import { useFormspark } from '@formspark/use-formspark';

export default function EmailCapture({ nextComponent, updateData, formID }) {
  const [email, setEmail] = useState('');
  const { backgroundColor, textColor } = useContextTheme();
  const [submit, submitting] = useFormspark({
    formId: formID,
  });

  const handleSubmit = async (e) => {
    e.preventDefault();
    try {
      const result = await submit({ email });
      updateData({ Email: result.email });
      setEmail('');
      setTimeout(() => nextComponent(), 10);
    } catch (error) {
      console.log(error);
    }
  };

  return (
    <>
      <div className="relative overflow-hidden">
        <SVGPlane className="absolute plane right-0 lg:right-28 bottom-1/3 lg:bottom-1/2 z-0" />

        <div
          className="grid sm:grid-cols-1 md:grid-cols-2 h relative"
          style={{
            'margin-left': '2rem',
            'margin-right': '2rem',
            'margin-top': '2rem',
            'margin-bottom': '2rem',
          }}
        >
          <Image
            alt={'Hot Meal Day'}
            height="260"
            layout="responsive"
            objectFit="cover"
            src={'/images/keepInTouch.jpeg'}
            width="400"
          />
          <div className="relative sm:pl-5 md:pl-10 lg:pl-10 overflow-hidden">
            <div>
              <h2 className="text-3xl md:text-5xl md:text-left pb-3 font-bold">
                {'Keep In Touch'}
              </h2>
              <div className="">
                <p className=" text-l md:w-10/12">
                  {
                    'Get on our email list and we’ll keep you up to date with all that is going on with your community that we’re involved in.'
                  }
                </p>
                <p className={`pt-5 text-l ${textColor}`}>
                  {'Enter Your Email'}
                </p>
                <form className="lg:flex md:items-end" onSubmit={handleSubmit}>
                  <input
                    className={`appearance-none border border-gray-300 rounded h-full py-3 mb-2 lg:mb-0 mr-0 lg:mr-4 w-full px-3 ${textColor} ${backgroundColor} leading-tight focus:outline-none focus:shadow-outline`}
                    onChange={(value) => {
                      setEmail(value.target.value);
                    }}
                    // placeholder="Enter Your Email"
                    required
                    type="email"
                    value={email}
                  />
                  <button
                    aria-label="donate-btn"
                    className="btn btn-accent rounded-sm mt-5  btn-size"
                    disabled={submitting}
                    type="submit"
                  >
                    {'Submit'}
                  </button>
                  <div className="p-0 md:pb-20" />
                </form>
              </div>
            </div>
          </div>
        </div>
      </div>
      <style jsx>{`
        .btn-size {
          display: flex;
          margin: 0 5px;
          overflow-wrap: break-word;
          word-wrap: break-word;
          hyphens: auto;
          white-space: nowrap;
        }
        .plane {
          z-index: -10;
        }

        @media (min-width: 768px) {
          .section-box {
            max-width: 1280px;
            box-shadow: rgba(14, 30, 37, 0.082) 4px 4px 4px 0px,
              rgba(14, 30, 37, 0.096) 4px 4px 12px 0px;
            /* border-radius: var(--rounded-box, 1rem); */
          }
          .h {
            height: 400px;
          }
        }
      `}</style>
    </>
  );
}

```