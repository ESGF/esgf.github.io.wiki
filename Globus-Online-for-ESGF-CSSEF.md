
| Wiki Reorganisation |
|:-------------------:|
| This page has been classified for reorganisation.  It has been given the category **MOVE**. |
| The content of this page will be revised and moved to one or more other pages in the new wiki structure. |


<html lang="en-US" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
  <head>
    <meta content="text/html; charset=UTF-8" http-equiv="Content-Type" />
    <title>Globus Online | Globus Online for ESGF/CSSEF</title>
    <meta content="IE=edge" http-equiv="X-UA-Compatible" />
    <meta content="index,follow" name="robots" />
    <meta content="M98jDFEb67fQf5ttSBhEibWxcD8aandcA3Lu5cWO60I" name="google-site-verification" />
    <link href="./Globus%20Online%20for%20ESGF%20CSSEF_files/Globus%20Online%20for%20ESGF%20CSSEF.html"
      rel="canonical" />
  </head>
  <body>
    <div>
      <h1 class="entry-title">Globus Online for ESGF/CSSEF</h1>
      <div class="entry-content">
        <p>ESGF/CSSEF uses Globus Online for data transfer solutions. Globus
          Online addresses the challenges faced by researchers in moving,
          sharing, and archiving large volumes of data among distributed sites.
          With Globus Online, you hand off data movement tasks to a hosted
          service that manages the entire operation, monitoring performance and
          errors, retrying failed transfers, correcting problems automatically
          whenever possible, and reporting status to keep you informed so that
          you can focus on your research. Command line and web-based interfaces
          are available. The transfer process can be started and monitored from
          any location with an Internet connection, e.g. from your university,
          airport, or home.</p>
        <ol>
          <li><a href="http://go.wordpress.globuscs.info/esgf/#portal">Instruction
              for using Globus Online from ESGF Portal</a></li>
          <ol>
            <li><a href="http://go.wordpress.globuscs.info/esgf/#portaldownload">Using
                Globus Online for downloading to your machine</a></li>
            <li><a href="http://go.wordpress.globuscs.info/esgf/#portalTransfer">Using
                Globus Online to transfer to other servers</a></li>
          </ol>
          <li><a href="http://go.wordpress.globuscs.info/esgf/#videos">Videos on
              using Globus Online from ESGF Portal</a></li>
        </ol>
        <h2 id="portal">Instructions for using Globus Online from ESGF Portal</h2>
        <h3 id="portaldownload">Using Globus Online for downloading to your
          machine</h3>
        <p>ESGF Portal has an option for downloading data via Globus Online.
          This document outlines the steps for transferring the dataset from the
          data cart in the portal to your local machine or to a server.</p>
        <ol>
          <li> Log into ESGF Portal <img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer//cssef_esg_1.png" />
            <p>Figure 1: Choose Login option</p>
            <p> <img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
                src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_2.png" />
            </p>
            <p>Figure 2: Provide ESGF OpenID</p>
            <p><img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
                src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_3.png" />
            </p>
            <p>Figure 3: Provide ESGF password</p>
          </li>
          <li> Search and added datasets to the data cart, and choose <em>Globus
              Online</em> option for download. <img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_4.png" />
            <p>Figure 4: Choose Globus Online as transfer option</p>
          </li>
          <li> If you have a Globus Online account, log in using Globus Online
            username and password. If you don’t click on <em>Sign Up with
              Globus Online</em> option.<br />
            <img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_5.png" />
            <p> Figure 5: Choose option to sign up for Globus Online</p>
          </li>
          <li> Complete the form and sign up for a new Globus Online account. It
            may take a few minutes to provision your account. Once done, click
            on <em>Let’s Go</em><img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_6.png" />
            <p>Figure 6: Complete the form for Globus Online account</p>
            <p><img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
                src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_7.png" />
            </p>
            <p>Figure 7: Your account will be provisioned</p>
            <p><img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
                src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_8.png" />
            </p>
            <p>Figure 8: Click on Let’s Go</p>
          </li>
          <li> If you have not installed Globus Connect before, select one of
            the links below and follow the instructions.
            <div class="linkTitle"><a href="http://support.globusonline.org/entries/23879396">Globus
                Connect for Mac OS X</a></div>
            <div class="linkSub">Mac OS X 10.4 or higher (Intel only)</div>
            <div class="linkTitle"><a href="http://support.globusonline.org/entries/23881557"
                title="Globus Connect for Linux">Globus
                Connect for Linux</a></div>
            <div class="linkSub">Linux (32 or 64 bit x86, most common
              distributions)</div>
            <div class="linkTitle"><a href="http://support.globusonline.org/entries/24000367">Globus
                Connect for Windows</a></div>
            <div class="linkSub">Windows (XP, Vista, 7)</div>
          </li>
          <li> Once Globus Connect is installed, you may now browse to your
            local machine using the name you provided during installation.<img width="580"
              style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_13.png" />
            <p>Figure 12: Select Globus Connect endpoint</p>
          </li>
          <li> Browser to the directory you want the file transferred, and click
            <em>Proceed</em> <img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_15.png" />
            <p>Figure 13: Browse to directory to transfer to</p>
          </li>
          <li> Provide your ESGF password to start the transfer.<img width="580"
              style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_16.png" />
            <p>Figure 14: ESGF password</p>
          </li>
          <li> Transfer will be submitted to Globus Online, and you will be
            notified when it is completed. You can also monitor the status by
            clicking on the View Transfer link.<img width="580" style="margin-top: 20px;border:solid 1.5px #3f3f3f"
              src="https://raw.github.com/ESGF/esgf.github.io/master/media/images/globustransfer/cssef_esg_17.png" />
            <p>Figure 15: Submit transfer</p>
          </li>
        </ol>
        <p><b>Note:</b> You need to create a Globus Online account only once,
          and setup Globus Connect only once for a local machine.</p>
        <h3 id="portalTransfer">Using Globus Online to transfer to other servers</h3>
        <p>If the machine you want to move data to already has a Globus Online
          endpoint, you can move to that machine without installing any
          software.</p>
        <ol>
          <li> Log into ESGF Portal
          </li>
          <li> Search and added datasets to the data cart.
          </li>
          <li> Choose <em>Globus Online</em> option for download
          </li>
          <li> If you have a Globus Online account, log in using Globus Online
            username and password. If you don’t click on <em>Sign Up</em>
            option.
          </li>
          <li> Complete the form and sign up for a new Globus Online account. It
            may take a few minutes to provision your account. Once done, click
            on <em>Let’s Go</em>
          </li>
          <li> On the drop down, select the machine you want to transfer to. You
            can search by typing in a name. For example typing in <em>nersc</em>,
            will give you list of servers there.
          </li>
          <li> You will be prompted to authenticate to the selected machine, and
            the you can choose the directory into which you want the files
            transferred, and click <em>Proceed</em>
          </li>
          <li> Provide your ESGF password to start the transfer
          </li>
          <li> Transfer will be submitted to Globus Online, and you will be
            notified when it is completed. You can also monitor the status by
            clicking on the View Transfer link.
          </li>
        </ol>
        <h2 id="videos">Videos</h2>
        <p>There are two videos provided here that demonstrate use of Globus
          Online with ESGF portal:</p>
        <ol>
          <li>If you already have a Globus Online account, this video provides a
            quick <a href="http://www.youtube.com/watch?v=Zv2Niyskym0">overview</a></li>
          <li>If you are new to Globus Online, this video provides
            detailed step by step <a href="https://www.youtube.com/watch?v=5hsRw4GELCE">instructions</a>.</li>
        </ol>
      </div>
    </div>
  </body>
</html>
