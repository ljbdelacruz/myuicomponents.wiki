import React, { Component } from 'react';

import { AppRegistry, ActivityIndicator, StyleSheet, View } from 'react-native';

import { Router, Scene } from 'react-native-router-flux';

import Login from './app/src/Login';

import Signup from './app/src/Signup';

import SignupVerify from './app/src/SignupVerify';

import ForgotPasswordOTP from './app/src/ForgotPasswordOTP';

import ForgotPassword from './app/src/ForgotPassword';

import Main from './app/src/Main';

class MianClass extends Component {
  constructor(props) {
    super(props);
    this.state = {
        loading: false,
        login: false,
        main: true
    };
  }
  componentDidMount() {
    this.checkToken();
  }
  checkToken = () => {
      store.get('user').then(user => {
        axios.get(ENV.url+'/check',{
          headers: {
              'Content-Type': 'application/json',
              'X-Requested-With': 'XMLHttpRequest',
              'Authorization': 'Bearer '+ user._token
          }
      })
      .then(response => {
        this.setState({ loading: true, main: true, login: false });
      })
      .catch(error => {
          this.setState({ loading: true, main: false, login: true });
      });
    })
  }
   render() {
     if(!this.state.loading) {
       return(
        <View style={styles.mainView}>
          <View style={styles.contentView}>
            <ActivityIndicator size={50} color='#03dac7' />
          </View>
        </View>
       )
     } else {
      return (
        <ThemeProvider>
          <Router>
            <Scene key='root' hideNavBar={true}>
              <Scene key='login' component={Login} title='Login' initial={this.state.login}/>
              <Scene key='signup' component={Signup} title='Sing Up'/>
              <Scene key='signupverification' component={SignupVerify} title='Sing Up Verification'/>
              <Scene key='forgotpasswordotp' component={ForgotPasswordOTP} title='Request OTP'/>
              <Scene key='forgotpassword' component = {ForgotPassword} title='Forgot Password'/>
              <Scene key='Main' component={Main} title='Main' initial={this.state.main}/>
            </Scene>
          </Router>
        </ThemeProvider>
      )
     }
   }
}

const styles = StyleSheet.create({
  mainView: {
      flex: 1,
      flexDirection: 'row',
      justifyContent: 'center',
      alignItems: 'center',
      backgroundColor: '#04c4ab',
      width: '100%'
  },
  contentView: {
      width: '85%'
  }
});

export default MianClass
AppRegistry.registerComponent('MianClass', () => MianClass)